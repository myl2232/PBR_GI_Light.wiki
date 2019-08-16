Welcome to the PBR_GI_Light wiki!
## Unity Shadow
#### 阴影有烘焙和实时两种，即ShadowMap和ShadowMask。移动设备上大部分是静态烘焙阴影，角色（尤其是主角）一般都用实时阴影。针对平行光投射阴影，分为Hard和Soft(pcf)两种，主要区别在于采样范围和方式。