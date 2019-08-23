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