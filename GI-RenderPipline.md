1. ### LIGHTMAP_ON vs DYNAMICLIGHTMAP_ON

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

    下面是lightmap的uv计算：

        inline half4 VertexGIForward(VertexInput v, float3 posWorld, half3 normalWorld)

    在VertexInput中uv0是原始uv，uv1用于静态lightmap，uv2用于动态lightmap，在这个函数中组织了ambientOrLightMapUV，rg是static lightmap使用，zw是dynamic lightmap使用，会在FrameMentGI中赋值给UnityGIInput.lightmapUV。

     然后是GI：
     
         inline UnityGI UnityGI_Base(UnityGIInput data, half occlusion, half3 normalWorld)
 
    计算GI，使用lightmapUV，静态和动态lightmap分别加入了间接光的diffuse，如下：

         UnityGI o_gi;
         o_gi.indirect.diffuse= SubtractMainLightWithRealtimeAttenuationFromLightmap (..)

2. ###