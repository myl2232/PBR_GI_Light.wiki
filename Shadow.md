
## Unity Shadow
#### 阴影有烘焙和实时两种，即ShadowMap和ShadowMask。移动设备上大部分是静态烘焙阴影，角色（尤其是主角）一般都用实时阴影。针对平行光投射阴影，分为Hard和Soft(pcf)两种，主要区别在于采样范围和方式。
* #### SHADOWS_SCREEN是是否接受投影的关键。在引擎层面，Opaque和Alphatest队列的对象都会开启这个关键字，而Transparent队列则会关闭。UnitySampleShadowmap(注意大写首字母！)是针对点光和spotlight的阴影计算，而unitySampleShadow则是针对开启SHADOWS_SCREEN的情况，即平行主光。另外在实时阴影层面，静态物体occlusion使用shadowmask，动态或其他对象使用light probe volume。而且阴影是可以带有颜色的，纯粹的黑色阴影实际很少。阴影暗部可进行补光（Baked light, 如守望先锋）
        阴影的作用通过UNITY_SHADOW_ATTENUATION(...)施加在渲染对象上。
        UnityGI_Base(UnityGIInput data, half occlusion, half3 normalWorld)
        {
           o_gi.light.color *= data.atten;
        } 
* #### 观察堆栈：
1. **渲染之前的准备工作：**

       ForwardShaderRenderLoop::PrepareShadowMaps()
       --SetupLightContext()
       ---PrepareShadowMaps()
       ----PrepareShadowMapJobHeader()  -----// Create data for jobs

    平行光&透视视图才可用cascade shadow map(PSSM), 不开启CSM时则splitCount=1, 主要工作就是填充shadowHeader，如.dirData

       generate caster queue-->BeginRenderQueueExtraction()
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

     Prepares the shadowmap header 
    
     Culls the directional cascades 
     
     Calculates the shadow matrices 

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
         
    终于到了ShadowMapJob

         InvokeLightCommandBufferAllowAdd(shadowHeader.sharedLight, kRenderLightEvent_BeforeShadowMapPass...)
         device.ExecuteAsync(jobCountPerSplit[splitIndex], ShadowMapJob,(GfxDeviceAsyncCommand::ArgScratch**)nextJobBatch, header, shadowHeader.prepareShadowMapsFence);
         InvokeLightCommandBufferAllowAdd(shadowHeader.sharedLight, kRenderLightEvent_AfterShadowMapPass...)
         
     关于 ShadowMapJob(...)：调用RenderCasters(...)，处理shadowHeader.casterParts。
     
     最后，只有在ProjectSettings的Graphic Settings开启了cascade shadow，才会启动下一阶段CollectShadows。

* #### 关于阴影的计算细节
   对于实时阴影，有一个关键的shader变量_LightShadowData，Light组件开启Realtime Shadows就能看到它的意义： 
    
   各个通道含义如下：
      
       // R = 1-strength
       // G = 1.0 / shadowDistance
       // B = 1.0 / (shadowDistance - shadowStartFade)
       // A = -shadowStartFade / (shadowDistance - shadowStartFade)
    
   理论上点光源或spotlight最终的shadow来自shadowmap和shaowmask的最小的那个(shadowMask/subtructive)。默认使用ShadowMask Mode或Subtract Mode的时候开启了LIGHTMAP_SHADOW_MIXING，; 否则另外两种模式(RealtimeShadow/DistanceShadow)，是关闭这个宏的。对最终阴影的贡献如下：

       // Used by both the forward and the deferred rendering path
       half UnityMixRealtimeAndBakedShadows(half realtimeShadowAttenuation, half bakedShadowAttenuation, half fade)
       {
           ...
           if(LIGHTMAP_SHADOW_MIXING) //——>ShadowMask Mode|Subtract Mode
               return min(realtimeShadowAttenuation + fade, bakedShadowAttenuation);
           else                       //——>RealtimeShadow | DistanceShadow   
               return lerp(realtimeShadowAttenuation, bakedShadowAttenuation, fade);
       } 
    
   在C++中的堆栈如下：

        RenderForwardShadowMaps(...)                             //计算ShadowRadius
        ---ForwardShaderRenderLoop::CollectShadows(...)          //开启cascade才会进入
        ------ForwardShaderRenderLoop::SetLightShadowProps(...)  //填充_LightShadowData
        SetupLightmaps(...)
        ------ForwardShaderRenderLoop::SetLightShadowProps(...)  //填充_LightShadowData
    
    先根据Shadow Projection的方式计算shadowCenter, shadowRadius。Shadow Projection有Stable Fit和Close fit两种，默认使用前者。在Stable Fit模式下，开启SphereCulling，而裁剪半径由Shadow Distance决定。
        
        RenderForwardShadowMaps(...)
        --->CalculateSphericalShadowRange(...)
            {
                maxOffset = (1.0f - kShadowFadeRange) * 0.5f;// kShadowFadeRange = 0.2
                sphereOffset = maxOffset * (1 - fov/180);
                cullData.shadowCullCenter += (0, 0，-sphereOffset * ShadowDistance);//world sapce
                cullData.shadowCullRadius = ShadowDistance * (1.0f - sphereOffset);
             }

    经过上述计算，得到三个可用的值，ShadowDistance（QualitySettings中设置），ShadowRadius（比前者略小）以及ShadowCenter（输出为unity_ShadowFadeCenterAndType），随后是计算阴影衰减并填充_LightShadowData ：

        SetupLightmaps(...)
        -->SetLightShadowProps(...)
        ----->CalculateLightShadowFade(...)
     
    实际的计算过程：

         CalculateLightShadowFade(camera, shadowStrength, shadowDistance, shadowRadius, out _LightShadowData)
         {
             (_LightShadowData).x = 1 - shadowStrength;
             (_LightShadowData).y = camera.GetFar() / shadowDistance;
             const float shadowStartFade = shadowRadius- shadowDistance * kShadowFadeRange;
             const float shadowFadeInvLen = 1.0f / (shadowRadius - shadowStartFade);
             (_LightShadowData).z = shadowFadeInvLen;
             (_LightShadowData).w = -shadowStartFade * shadowFadeInvLen;
         }
         另外还填充了一个shader变量 unity_LightmapFade = _LightShadowData   

    最终调用RenderTexture* ComputeScreenSpaceShadowMap(...)，返回生成的screenShadowMap，根据相机空间画了一个远平面的QUAD，赋值于shadowCachingData.shadowMap，储存在ForwardShaderRenderLoop::m_Context.m_ShadowCache。

    最后，在已经开启shadowmap和realtimeShadow的情况下，在shader层面AutoLight.cginc，混合了实时阴影（realtimeShadowAttenuation）, 以及烘焙阴影（shadowMaskAttenuation，经由shadowmap采样得到），得到最终的阴影效果：
   
        half UnityComputeForwardShadows(float2 lightmapUV, float3 worldPos, float4 screenPos)
        {
            ...          
            fadeDist = distance(posWorld, shadowCenter);
            fade = fadeDist * _LightShadowData.z + _LightShadowData.w;
            //即fade = (fadeDist - startFade) / (ShadowDistance - startFade);
            return UnityMixRealtimeAndBakedShadows(realtimeShadowAttenuation, shadowMaskAttenuation, fade);
        }              
    
    注：观察fragForwardBaseInternal追踪shadow attention（UNITY_SHADOW_ATTENUATION）：

        ——>UNITY_LIGHT_ATTENUATION(atten, i, s.posWorld)
        ——>#define UNITY_SHADOW_ATTENUATION(a, worldPos) SHADOW_ATTENUATION(a)
        ——>#define SHADOW_ATTENUATION(a) unitySampleShadow(a._ShadowCoord)---最简单的平行光阴影
        ——>fixed shadow = UNITY_SAMPLE_SHADOW(_ShadowMapTexture, shadowCoord.xyz);
           shadow = _LightShadowData.r + shadow * (1-_LightShadowData.r);
           return shadow;
    
    GI的计算中同样用到了这种混合: UnityGI_Base(...)。 如果 (SHADOWS_SCREEN && LIGHTMAP_ON), 就采用这个计算（data.atten来自UNITY_LIGHT_ATTENUATION）
        
        data.atten = UnityMixRealtimeAndBakedShadows(data.atten, bakedAtten, UnityComputeShadowFade(fadeDist));
        o_gi.light.color *= data.atten;

 还有几项补充：

 1. 烘焙阴影要么来自shadowmask，要么来自LPPV。UnitySampleBakedOcclusion(lightmapUV, worldPos);    
 
        (SHADOWS_SHADOWMASK && LIGHTMAP_ON)  通过ShadowMask取阴影。
        (SHADOWS_SHADOWMASK && UNITY_LIGHT_PROBE_PROXY_VOLUME) 通过LPPV取得阴影。
        (SHADOWS_SHADOWMASK && !UNITY_LIGHT_PROBE_PROXY_VOLUME && !LIGHTMAP_ON) 通过ShadowMask取阴影。
           没有SHADOWS_SHADOWMASK只能通过LPPV取阴影。
        (!SHADOWS_SHADOWMASK && UNITY_LIGHT_PROBE_PROXY_VOLUME && !LIGHTMAP_ON) 

 2. 平行光的动态阴影(前提是没有用CSM的情况下，必须开启SHADOWS_SCREEN)
        
          //directional realtime shadow
          #if defined (SHADOWS_SCREEN)
          #if defined(UNITY_NO_SCREENSPACE_SHADOWS) && !defined(UNITY_HALF_PRECISION_FRAGMENT_SHADER_REGISTERS)
            realtimeShadowAttenuation = unitySampleShadow(mul(unity_WorldToShadow[0], unityShadowCoord4(worldPos, 1)));
    
 3. SpotLight阴影需要开启SHADOWS_DEPTH，点光源阴影需要开启SHADOWS_CUBE,
       它们都通过inline fixed UnitySampleShadowmap (float4 shadowCoord)计算实时阴影。
       这个时候可以看到软阴影的作用，如PCF。

 4. 对于Cascade实时阴影的HardShadow和SoftShadow，在Internal-ScreenSpaceShadows.shader当中有明确区分，它在引擎中标记为Screenspace ShadowMap。
   
        HardShadow => fixed shadow = UNITY_SAMPLE_SHADOW(_ShadowMapTexture, shadowCoord);
        SoftShadow => half shadow = UnitySampleShadowmap_PCF5x5(coord, receiverPlaneDepthBias); 
        shadow = lerp(_LightShadowData.r, 1.0, shadow);

    Strength在最终shadow中的作用是：Shadow(即attenuation) = (1-Strength) * (1 - SampleShadow) + SampleShadow;   

* #### ShadowMap的size：(qualityShift来自QualitySettings的Shadows->Shadow Resolution)

      /* shadow quality (0 = best, larger numbers worse)*/
      qualityShift = kQSShadowResolutionCount - 1 - lightShadowResolution;//4-1-resolution
      int CalculateShadowMapSize(...,int qualityShift,...)
      const float kMultPoint = 1.0f; // Assume "Very High" shadow map resolution is 1x screen size for point lights.
      const float kMultSpot = 2.0f;  // Assume "Very High" shadow map resolution is 2x screen size for spot lights.
      const float kMultDir = 3.8f;   // Assume "Very High" shadow map resolution is almost 4x of screen size for directional lights.
  
  对于Directional Light，size的大小如下：(1220x707的屏幕，得到2048的size)

      int viewSize = int(std::max(cullData.viewWidth, cullData.viewHeight));
      mapSize = NextPowerOfTwo(int(viewSize * kMultDir));
      mapSize >>= qualityShift;
       
* #### QualitySettings设定了Cascade多级设置（0,2,4）：

          void SetupShadowCullData(const ScriptableCullingParameters& cameraPropertiesParam, 
                            const ShaderReplaceData& shaderReplaceData, 
                            const SceneCullingParameters* sceneCullParams, 
                            float shadowDistance, ShadowProjection shadowProjection, ShadowCullData& cullData)
          {
             ...
             cullData.shadowDistance = shadowDistance;
             ...
          }

    splitCount = 2 或 4。

          // from Parallel Split Shadow Maps paper: practical splitting scheme
          // outDistances is array of size [splitCount+1] with near&far distances for each split
          // outPercentages is the same, only percentages of shadowFarPlane distance (0.5 = 50% of distance)
          static void CalculatePSSMDistances(float nearPlane, float shadowFarPlane, int splitCount, float* outDistances, float* outPercentages)
          {
            ...
            outDistances[splitCount] = shadowFarPlane;//shadowFarPlane即ShadowDistance, outDistances数组大小为 
            kMaxShadowCascades + 1;
           }

   如果cascade < splitCount, 第一级为cameraNear，然后 outDistances[splitCount] = shadowDistance, 其他分别为outDistances[i] = nearPlane + (shadowFarPlane - nearPlane) * outPercentages[i];

   如果cascade > splitCount, 那么shadowHeader.dirData.splitDistances[i] = shadowHeader.dirData.splitDistances[i - 1] * 1.01f，即上一级cascade distance与下一级在size上是1.01倍的关系。// fill the unused shadow cascade distances with consistent data (just slightly larger value for each).

      示例：shadowDistance=70，Two Cascade，五级distance分别为(0.069 , 23.578 , 70 , 70.699 , 71.406)
      RenderTexture* ForwardShaderRenderLoop::CollectShadows(...)---渲染阴影时使用splitDistance。
      _LightSplitsNear = splitDistances[0]
      _LightSplitsFar = splitDistances[1]

* #### TierSettings具有决定意义，如GetGraphicsSettings().GetTierSettings().useCascadedShadowMaps，只有为true才能使用QualitySettings.shadowCascades。同时，CSM在移动平台被限制为只有一个cascade，即等同于没有开启。
* #### SetupObjectLightmaps(*renderLoop.m_LightmapSettings, rs.lightmapIndex, passContext)------设定各项shadow keyword
* #### 一项优化：烘焙阴影也受RealtimeShadow Strength调整的影响：

          inline UnityGI UnityGI_Base(UnityGIInput data, half occlusion, half3 normalWorld)
          {
              .....
              // Base pass with Lightmap support is responsible for handling ShadowMask / blending here for performance reason
              #if defined(HANDLE_SHADOWS_BLENDING_IN_GI)
                  half bakedAtten = saturate(UnitySampleBakedOcclusion(data.lightmapUV.xy, data.worldPos))+_LightShadowData.x;
                ...
              #endif
              .....
           }


