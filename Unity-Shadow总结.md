Welcome to the PBR_GI_Light wiki!
## Unity Shadow
#### 阴影有烘焙和实时两种，即ShadowMap和ShadowMask。移动设备上大部分是静态烘焙阴影，角色（尤其是主角）一般都用实时阴影。针对平行光投射阴影，分为Hard和Soft(pcf)两种，主要区别在于采样范围和方式。
* ### SHADOWS_SCREEN是是否接受投影的关键。在引擎层面，Opaque和Alphatest队列的对象都会开启这个关键字，而Transparent队列则会关闭。
        阴影的作用通过UNITY_SHADOW_ATTENUATION(...)施加在渲染对象上。
        UnityGI_Base(UnityGIInput data, half occlusion, half3 normalWorld)
        {
           o_gi.light.color *= data.atten;
        } 
* ### 观察堆栈：
1. **渲染之前的准备工作：**

       ForwardShaderRenderLoop::PrepareShadowMaps()
       --SetupLightContext()
       ---PrepareShadowMaps()
       ----PrepareShadowMapJobHeader()  -----// Create data for jobs

    平行光&透视视图才可用cascade shadow map(PSSM), 不开启CSM时则splitCount=1, 主要工作就是填充shadowHeader，如.dirData

       generare caster queue-->BeginRenderQueueExtraction()
       shadowHeader.depthFormat = settings.prefer32BitShadowMaps ? kDepthFormatMin24bits_Stencil : kDepthFormatMin16bits_NoStencil;
       enum DepthBufferFormat
       {
         kDepthFormatNone = 0,   // no depth buffer (d3d11 graphics caps depends on this being the first enum value)
         kDepthFormatMin16bits_NoStencil,    // at least 16 bits depth buffer, no stencil                              
         kDepthFormatMin24bits_Stencil,      // at least 24 bits depth buffer, with a stencil
         kDepthFormatCount       // keep this last!
       };
       allow high quality shadow ---> #define kVRAMEnoughForLargeShadowmaps 480   // VRAM MB after which we allow even higher resolution shadow maps
    最终：
        JobDataGuardian::ScheduleJobGuarded(shadowHeader.prepareShadowMapsFence, PrepareShadowMapsJob, headerPtr);
2. **PrepareShadowMapsJob:(主要是准备ShadowCaster)：**

     *Prepares the shadowmap header* 
     
     *Culls the directional cascades* 
     
     *Calculates the shadow matrices* 

     split划分规则：1x1,2x1,2x2  shadowHeader.dirData.cascadeCount=0(不开启csm)     
     SetupDirectionalLightShadowCamera(..., const MinMaxAABB& casterBounds, ShadowCascadeInfo& outCascade)--<非常庞杂，需要仔细研读>
     MultiplyMatrices4x4(&texMatrix, &cascade.shadowMatrix, &outShadowMatrices[splitIndex]);
     
      **Do initial light placement:**
       
         Vector3f initialLightPos = center - axisZ * castersRadius * 1.2f;         
         outCascade.lightMatrix.SetPositionAndOrthoNormalBasis(initialLightPos, axisX, axisY, axisZ);      
         获得阴影矩阵outCascade.shadowMatrix, 阴影矩阵用于输出到ps进行采样。
       
     **有一个同步顺序：**
      
         *make sure the prepareShadowMap jobs are done.*
         SyncFence(shadowHeader.prepareShadowMapsFence);---同步上一帧的数据
         *initialize state*
         PrepareStateForShadowMap(header, passContext);----重新准备数据
3. **渲染阴影：**
        
    shadowMap渲染路径。(每个RenderNode shader层面的ShadowCaster, 烘焙对象自然被剔除了)

         ForwardShaderRenderLoop::RenderForwardShadowMaps(...)         
         void ForwardShaderRenderLoop::RenderForwardShadowMaps(...)
         ---void ForwardShaderRenderLoop::RenderLightShadowMaps(...)
         -------RenderTexture* RenderShadowMaps(...)
         -----------RenderTexture::SetActive(shadowMap, 0, kCubeFaceUnknown, 0, rtFlags);--渲染到_ShadowMapTexture
         PrepareHeadersForShadowJobs(jobs, jobCountPerSplit, splitCount, shadowHeader, passContext, shadowMap);
         <准备"(ShadowMapJobHeaderScratch** jobs)",即具备shadowcaster的对象>
         
    终于到了ShadowMapJob：

         InvokeLightCommandBufferAllowAdd(shadowHeader.sharedLight, kRenderLightEvent_BeforeShadowMapPass...)
         device.ExecuteAsync(jobCountPerSplit[splitIndex], ShadowMapJob,(GfxDeviceAsyncCommand::ArgScratch**)nextJobBatch, header, shadowHeader.prepareShadowMapsFence);
         InvokeLightCommandBufferAllowAdd(shadowHeader.sharedLight, kRenderLightEvent_AfterShadowMapPass...)
         
     关于 ShadowMapJob(...)：
     
     最后，只有在ProjectSettings的Graphic Settings开启了cascade shadow，才会启动下一阶段CollectShadows。

* ### 关于实时阴影
1. 有一个关键的shader变量_LightShadowData，Light组件开启Realtime Shadows就能看到它的意义： 
       
       ForwardShaderRenderLoop::CollectShadows(...)
       ---ForwardShaderRenderLoop::SetLightShadowProps(...)
   Strength属性存放于_LightShadowData.x = 1 - Strength;
       
       (_LightShadowData).y = camera.GetFar() / shadowDistance;
       const float shadowStartFade = shadowSphereRange - shadowDistance * kShadowFadeRange;
       const float shadowFadeInvLen = 1.0f / (shadowSphereRange - shadowStartFade);
       (_LightShadowData).z = shadowFadeInvLen;
       (_LightShadowData).w = -shadowStartFade * shadowFadeInvLen;

   最终调用RenderTexture* ComputeScreenSpaceShadowMap(...)，返回生成的screenShadowMap，过程中根据相机空间画了一个远平面的QUAD，赋值于shadowCachingData.shadowMap，储存在ForwardShaderRenderLoop::m_Context.m_ShadowCache。