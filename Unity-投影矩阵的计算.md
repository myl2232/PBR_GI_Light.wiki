
###  SetupDirectionalLightShadowCamera-----构造lightmatrix

###  PrepareShadowMapsJob---MultiplyMatrices4x4(&texMatrix, &cascade.shadowMatrix, &outShadowMatrices[splitIndex]);---输出到shadowHeader.outShadowMatrices

###  RenderLightShadowMaps----memcpy(shadowCachingData.shadowMatrices, header.outShadowMatrices, sizeof(shadowCachingData.shadowMatrices));----拷贝到ShadowCache

###  RenderLightShadowMaps---- shadowMap.shadowMatrix = shadowCachingData.shadowMatrices[0];

### params.GetWritableMatrixParam(kShaderMatWorldToShadow) = shadowMatrix;---最后输出到 // shadow matrix

####  即void ForwardShaderRenderLoop::RenderLightShadowMaps(...)
         -----memcpy(shadowCachingData.shadowMatrices, header.outShadowMatrices, sizeof(shadowCachingData.shadowMatrices));
         ------RenderTexture* shadowTex = CollectShadows(...)
                ------SetLightShadowProps(...)
                   -----params.GetWritableMatrixParam(kShaderMatWorldToShadow) = shadowMatrix;