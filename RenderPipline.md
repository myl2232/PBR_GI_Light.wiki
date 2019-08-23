* #### 主要的前向渲染过程如下：

      void DoForwardShaderRenderLoop(
          const RenderLoopContext& ctx,
          RenderObjectDataContainer& objects,
          const CullResults& cullResults,
          bool opaque,
          bool disableDynamicBatching,
          bool clearFrameBuffer,
          Camera::RenderFlag cameraRenderFlag)
      {
          ForwardShaderRenderLoop* renderLoop;
          ...
      } 

  首先，预处理shadow的步骤：
   
      renderLoop->PrepareShadowMaps(mainDirShadowLight, cullResults);
      const ShadowMapJobHeader* PrepareShadowMaps(const CullResults& cullResults, const ActiveLight& activeLight, const MinMaxAABB& receiverBounds)
      ...

  其次，是核心的渲染流程：

      renderLoop->PerformRendering()--调用入口
      .....
      StartRenderJobs(renderPassDataSortFence, opaque, mixShadowMaskAndRealtimeShadow, defaultPassContext);---调用如下：
      device.ExecuteAsync(...)---调用如下：
      static void ForwardRenderLoopJob(GfxDeviceAsyncCommand::ArgScratch* scratch, const GfxDeviceAsyncCommand::Arg* arg)---核心流程
      .....
  
  可以看到预处理shadow是最外面的函数PrepareShadowMaps()来做的，主要是根据CullResult做了一次删减。通过五个队列来判断，一般只有前两个起作用

      enum
      {
          kStaticRenderers = 0,
          kDynamicRenderer,
          kSceneIntermediate,
          kCameraIntermediate,
       #if ENABLE_TERRAIN
          kTreeRenderer,
       #endif
          kVisibleListCount
      };

  (下面的shadow渲染过程可以参见 https://github.com/myl2232/PBR_GI_Light/wiki/Shadow )

* #### BatchRender是底层使用的渲染器。
    RenderNode.h 中 ExecuteBatchedCallback executeBatchedCallback; 

    配置了多种BatchRender,
 
        如RenderMultipleMeshes(..), BillboardRenderer_RenderMultiple(..), 
        DrawInstancedMeshIntermediateRendererWithInstancing(..), DrawIndirectMeshIntermediateRendererBatched(..), 
        DrawUtil::DrawLineOrTrailFromNodeQueue(..), s_MultipleRenderCallback[0][maskInteraction](..), 
        DrawSpriteBatchedFromNodeQueue(..)

    总入口void BatchRenderer::EndLoopFlush()

    静态合批的条件： node.rendererData.m_StaticBatchInfo.subMeshCount > 0

    动态合批的条件：

         bool useDynamicBatching = meshBuffers.indexBuffer != NULL
                && renderData.extraArgs->enableDynamicBatching
                && batchIndexCount < kDynamicBatchingIndicesThreshold
                && topology != kPrimitiveLineStrip
                && secondaryMesh == NULL
                && !IsOddNegativeScaleTransform(node.rendererData.m_TransformInfo.transformType)
                && CanUseDynamicBatching(*mesh, dynamicBatchChannels, batchVertexCount, firstSubMesh.baseVertex)
  
     很苛刻，最终还是走void DrawUtil::DrawMeshRawFromNodeQueue(...)

         m_Context->m_Camera->SetupRender(passContext, cameraRenderFlag | Camera::kRenderFlagSetRenderTarget);
     
     完成最终的backbuffer拷贝，并复制到屏幕。