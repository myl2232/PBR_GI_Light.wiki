* #### Light RenderMode： Important/ not Important
   
       void FindForwardLightsForObject(...)
       {
            if(camera.renderPath == legacy Vertex lit)
            {
                最多8个vertex light。
            }
            //main light + SH + additive lights as result
            else                    
            {
                if (当前不是主光源 && 设置为Important && 是平行光 && 没有Light cookies)，那它就是Add Pass中使用光源。
                if (当前光源没有lightmap && 不是平行光 && 当前的vertex light不到4个), 那它做为vertex light。  
                if (当前光源没有lightmap && 当前的vertex light超过了4个)， 那它做为球协光源，可以是平行光也可以不是。
            }            
       }
   
