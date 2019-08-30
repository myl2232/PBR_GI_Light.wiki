* #### 间接光照的来源： LIGHTMAP_ON | DYNAMICLIGHTMAP_ON | UNITY_SHOULD_SAMPLE_SH（light prob / ambient）

       struct UnityGIInput
       {
          UnityLight light; // pixel light, sent from the engine
          float3 worldPos;
          half3 worldViewDir;
          half atten;
          half3 ambient;
          // interpolated lightmap UVs are passed as full float precision data to fragment shaders
          // so lightmapUV (which is used as a tmp inside of lightmap fragment shaders) should
          // also be full float precision to avoid data loss before sampling a texture.
          float4 lightmapUV; // .xy = static lightmap UV, .zw = dynamic lightmap UV
          ..
        }

1. 首先是vs阶段的GI准备，包括lightmap的uv计算以及Sample_SH的颜色输出：

           inline half4 VertexGIForward(VertexInput v, float3 posWorld, half3 normalWorld)
           {
              LIGHTMAP_ON ——> ambientOrLightmapUV.xy = v.uv1.xy * unity_LightmapST.xy + unity_LightmapST.zw;
            
              DYNAMICLIGHTMAP_ON ——> v.uv2.xy * unity_DynamicLightmapST.xy + unity_DynamicLightmapST.zw;
            
              UNITY_SHOULD_SAMPLE_SH && VERTEXLIGHT_ON ——> ambientOrLightmapUV.rgb = Shade4PointLights (
                  unity_4LightPosX0, unity_4LightPosY0, unity_4LightPosZ0,
                  unity_LightColor[0].rgb, unity_LightColor[1].rgb, unity_LightColor[2].rgb, unity_LightColor[3].rgb,
                  unity_4LightAtten0, posWorld, normalWorld);
           }

      ##### 注：此处可额外关注C++中kShaderVecUnityLightmapST以及kShaderVecUnityDynamicLightmapST，它们是构成间接光的主要部分。 
  
      在VertexInput中uv0是原始uv，uv1用于静态lightmap，uv2用于动态lightmap，在这个函数中组织了ambientOrLightMapUV，rg是static lightmap使用，zw是dynamic lightmap使用，会在FrameMentGI中赋值给UnityGIInput.lightmapUV。

      RenderNode的数据部分struct SharedRendererData，包含了 
   
          Vector4f m_LightmapST[kLightmapTypeCount];       ///< Lightmap tiling and offset

      由此通过LightmapSTCache::ApplyLightmapST(..)传入shader中unity_LightmapST或unity_DynamicLightmapST，算出ambientOrLightmapUV.xyzw (x y是静态lightmapuv，zw是动态lightmapuv。但是如果开启了(light probe / ambient)，那么ambientOrLightmapUV.rgb是直接作为间接光提供的 )。
 
2. 计算GI，UnityGI_Base下对于lightmapUV的使用。
   
    使用lightmapUV，静态或动态lightmap分别加入了间接光的diffuse：

          inline UnityGI UnityGI_Base(UnityGIInput data, half occlusion, half3 normalWorld)
          {
               UnityGI o_gi;
               bakedColorTex = UNITY_SAMPLE_TEX2D(unity_Lightmap, data.lightmapUV.xy);
               o_gi.indirect.diffuse += DecodeLightmap(bakedColorTex) (..) //lightmap
               或          
               realtimeColorTex = UNITY_SAMPLE_TEX2D(unity_DynamicLightmap, data.lightmapUV.zw);    
               o_gi.indirect.diffuse += DecodeRealtimeLightmap(realtimeColorTex);        //dynamic lightmap                             
          }          

     ##### 注：如果是混合光照，并且不是ShadowMask模式，那就要在间接光中减去主光贡献。同时，如果开启了方向光烘焙，还要在间接光的最终贡献中加入方向光的贡献：
     
         DIRLIGHTMAP_COMBINED：开启方向光烘焙
              ——> o_gi.indirect.diffuse += DecodeDirectionalLightmap (bakedColor, bakedDirTex, normalWorld);
         LIGHTMAP_SHADOW_MIXING && !SHADOWS_SHADOWMASK && SHADOWS_SCREEN: Baked Indirect模式或Subtract模式
              ——> o_gi.indirect.diffuse = SubtractMainLightWithRealtimeAttenuationFromLightmap (o_gi.indirect.diffuse, data.atten, bakedColorTex, normalWorld);
        
     如果没有lightmap和dynamic lightmap，那么data.ambient就有意义了，它是由lightmapUV得到的顶点光照颜色。间接光则只来自(light probe / ambient) 

         // Should SH (light probe / ambient) calculations be performed?
         // - When both static and dynamic lightmaps are available, no SH evaluation is performed
         // - When static and dynamic lightmaps are not available, SH evaluation is always performed
         // - For low level LODs, static lightmap and real-time GI from light probes can be combined together
         // - Passes that don't do ambient (additive, shadowcaster etc.) should not do SH either.
         #define UNITY_SHOULD_SAMPLE_SH

     SAMPLE_SH记录到间接光，同样在UnityGI_Base(...)中：

         #if UNITY_SHOULD_SAMPLE_SH
           o_gi.indirect.diffuse = ShadeSHPerPixel(normalWorld, data.ambient, data.worldPos);
         #endif

* #### IBL的主要体现：

       inline half3 UnityGI_IndirectSpecular(UnityGIInput data, half occlusion, Unity_GlossyEnvironmentData glossIn)
       {
           ...
           half3 env0 = Unity_GlossyEnvironment (UNITY_PASS_TEXCUBE(unity_SpecCube0), data.probeHDR[0], glossIn);
       }

* #### 一些全局贴图的位置：
   GfxDeviceObjects.h定义了一些的全局贴图，如IBL需要的全局高光，可以在枚举中看到它们的含义：

       enum BuiltinPerRendererTexture
       {
           kLightMapRealTime,
           kLightMapRealTimeDir,
           kLightMapBaked,
           kLightMapBakedDir,
           kProbeProxyVolume,
           kSpecularCube1,
           kSpecularCube2,
           kBuiltInTextureCountMax
       };
   
   BuiltinShaderProgramsName.h定义了所有的全局环境贴图，如下：(以及全局变换矩阵，vec4变量等)
 
       enum BuiltinShaderTexEnvParam
       {
          kShaderTexEnvWhite = 0,
          kShaderTexEnvBlack,
          kShaderTexEnvRed,
          kShaderTexEnvGray,
          kShaderTexEnvGrey, // TODO: synonims
          kShaderTexEnvGrayscaleRamp,
          kShaderTexEnvGreyscaleRamp, // TODO: synonims
          kShaderTexEnvBump,
          kShaderTexEnvBlackCube,
          kShaderTexEnvLightmap,
          kShaderTexEnvUnityLightmapLight,
          kShaderTexEnvUnityLightmapDir,
          kShaderTexEnvUnityShadowMask,
          kShaderTexEnvUnityDynamicLightmap,
          kShaderTexEnvUnityDynamicDirectionality,
          kShaderTexEnvUnityDynamicNormal,
          kShaderTexEnvDitherMaskLOD,
          kShaderTexEnvDitherMaskLOD2D,
          kShaderTexEnvRandomRotation,
          kShaderTexEnvNHxRoughness,
          kShaderTexEnvSpecCube,
          kShaderTexEnvSpecCube1,
          kShaderTexEnvProbeVolumeSH,
          kShaderTexEnvCount
       };
       
   如kShaderTexEnvSpecCube就是用于shader中的unity_SpecCube0，用于在UnityGI_IndirectSpecular中计算IBL间接高光。在C++中可以在ReflectionProbeCache.cpp中看到生成过程。它们在shader中的名字由下面的宏定义：

       #define BUILTIN_SHADER_PARAMS_TEXENVS   \
       "white",                            \
       "black",                            \
       "red",                              \
       "gray",                             \
       "grey",                             \
       "grayscaleRamp",                    \
       "greyscaleRamp",                    \
       "bump",                             \
       "blackCube",                        \
       "lightmap",                         \
       "unity_Lightmap",                   \
       "unity_LightmapInd",                \
       "unity_ShadowMask",         \
       "unity_DynamicLightmap",            \
       "unity_DynamicDirectionality",      \
       "unity_DynamicNormal",              \
       "_DitherMaskLOD",                   \
       "_DitherMaskLOD2D",                 \
       "unity_RandomRotation16",           \
       "unity_NHxRoughness",               \
       "unity_SpecCube0",                  \
       "unity_SpecCube1",                  \
       "unity_ProbeVolumeSH"               \

* #### 动态lightmap，C++中的位置：RenderQueue.cpp

       static void SetupRealtimeLightmaps(const SharedLightmapSettingsData& lightmapper, UInt32 lightmapIndex, ShaderPassContext& passContext)

* #### normalWorld在GI中用到两处，一个是球协光照，一个是dir lightmap，参见Unity_GI(..)
* #### 最终的光照计算总结的好啊：(Diffuse + Specular) * shadow + (IndirectDiffuse + IndirectSpecular) * AO;
* #### Mixed Lighting烘焙模式: 使用混合光照可以理解为间接光照、直接光照、阴影之间进行混合。
    ![MixLighting Mode](https://github.com/myl2232/PBR_GI_Light/blob/master/image/MixLighting%20Mode.jpg)
    
    Baked Indirect ：图左，只烘焙间接光照。只生成一张Lightmap-0_comp_light图。

    Shadowmask ：图中，烘焙间接光照和阴影。生成Lightmap-0_comp_light和Lightmap-0_comp_shadowmask。

    Subtractive ：图右，烘焙直接光照、间接光照和阴影。也只有一张Lightmap-0_comp_light，只不过是减去了主光源的光照图。

    (引用自https://www.zhihu.com/people/shi-xin-fo/activities) 

    下面三张图分别是light，shadowmask，subtract_light

   ![ligthmap_light](https://github.com/myl2232/PBR_GI_Light/blob/master/image/Lightmap-0_comp_light.png)
   ![lightmap_shadowmask](https://github.com/myl2232/PBR_GI_Light/blob/master/image/Lightmap-0_comp_light%20-%20shadowmask.png)
   ![lightmap_subtract](https://github.com/myl2232/PBR_GI_Light/blob/master/image/Lightmap-0_comp_light%20-%20subtract.png)

* #### 现在的lightmap烘焙采用Progressive方式。可关注BakeContextManager.h 以及 PVRJobRender.h
    底层调用：

        PVRJobCompositeLightmap::FailureCodes PVRJobCompositeLightmap::CompositeLightmapSIMD(...)
        static void CompositeIndirect(int width, int height, const float& indirectIntensity, const math::float4* indirect, const float* indirectSampleCounts, math::float4* output)
        生成光照图等。
 
    到了rl层，使用GIBakeFrameShader.rlsl做最终的渲染。
    
        bool BakeContextManager::RenderLightmaps(const Hash128& hash, BakeLightmapTechnique* lightmapBake)
        bool LightmapBakeTechnique::Bake()---这里面填充了很多rl需要的参数
        void RenderTechnique::RenderFrame()----这是OpenRL的一套光线跟踪渲染插件的包装   

* #### 