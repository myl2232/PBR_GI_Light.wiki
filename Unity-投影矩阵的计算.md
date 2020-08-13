### 1. ShadowCasters---画出每个在投影相机下的对象到ShadowMap，
#### 提前设定了设备ViewMatrix为相机矩阵device.SetViewMatrix(m_Context->m_CurCameraMatrix);
#### 然后在rendershadowCaster阶段   GraphicsHelper::SetWorldViewAndProjection(device, NULL, &cascade.viewMatrix, &cascade.projMatrix);
#### 主要过程在 void ForwardShaderRenderLoop::RenderLightShadowMaps(...)
            -------------RenderTexture* RenderShadowMaps(...)

### 2. PrepareShadowMapsJob---SetupDirectionalLightShadowCamera-----构造lightmatrix，用于构建shadowmap所需要的投影矩阵，此时的相机已经是主相机了
####  outCascade.shadowMatrix = Multiply(texMatrix, Multiply(outCascade.projMatrix,outCascade.viewMatrix)), 其中 texMatrix ：
##### texMatrix(0, 0) = 0.5f;
##### texMatrix(1, 1) = 0.5f;
##### texMatrix(2, 2) = 0.5f;
##### texMatrix(0, 3) = 0.5f;
##### texMatrix(1, 3) = 0.5f;
##### texMatrix(2, 3) = 0.5f;

### 3. PrepareShadowMapsJob---MultiplyMatrices4x4(&texMatrix, &cascade.shadowMatrix, &outShadowMatrices[splitIndex]);---输出到shadowHeader.outShadowMatrices

### 4. RenderLightShadowMaps----memcpy(shadowCachingData.shadowMatrices, header.outShadowMatrices, sizeof(shadowCachingData.shadowMatrices));----拷贝到ShadowCache

### 5. RenderLightShadowMaps---- shadowMap.shadowMatrix = shadowCachingData.shadowMatrices[0];

### 6. 最后输出到 // shadow matrix

####  即void ForwardShaderRenderLoop::RenderLightShadowMaps(...)
         -----memcpy(shadowCachingData.shadowMatrices, header.outShadowMatrices, sizeof(shadowCachingData.shadowMatrices));
         ------RenderTexture* shadowTex = CollectShadows(...)
               ------SetLightShadowProps(...)
                      -----    params.GetWritableMatrixParam(kShaderMatWorldToShadow) = shadowMatrix;---即_World2Shadow,( unity_WorldToShadow )
               ------SetCascadedShadowShaderParams(...)
                      -----    params.SetMatrixParam(kShaderMatWorldToShadow1, shadowMatrices[1]);   ---即unity_World2Shadow1(unity_WorldToShadow[0],[1],[2])
                               params.SetMatrixParam(kShaderMatWorldToShadow2, shadowMatrices[2]);
                               params.SetMatrixParam(kShaderMatWorldToShadow3, shadowMatrices[3]);
