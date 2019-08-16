Welcome to the PBR_GI_Light wiki!
## Unity Shadow
#### 阴影有烘焙和实时两种，即ShadowMap和ShadowMask。移动设备上大部分是静态烘焙阴影，角色（尤其是主角）一般都用实时阴影。针对平行光投射阴影，分为Hard和Soft(pcf)两种，主要区别在于采样范围和方式。
* #### SHADOWS_SCREEN是是否接受投影的关键。在引擎层面，Opaque和Alphatest队列的对象都会开启这个关键字，而Transparent队列则会关闭。
        阴影的作用通过UNITY_SHADOW_ATTENUATION(...)施加在渲染对象上。
        UnityGI_Base(UnityGIInput data, half occlusion, half3 normalWorld)
        {
           o_gi.light.color *= data.atten;
        } 
* #### 观察堆栈：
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
