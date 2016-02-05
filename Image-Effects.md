### 이미지 이펙트(Image Effects)
* 이 그룹은 모든 Render Texture 기반의 전체 화면 이미지 후 처리를 다룹니다. ArtWork에 많은 시간을 쏟아 붓는 일 없이, 게임의 모양과 느낌에 많은 것들을 추가할 수 있습니다.
* 모든 이미지 효과는, 유니티의 OnRenderImage 함수로 만들어져 있습니다. 그러면 카메라에 붙어 있는 어떤 MonoBehavior에도 다양한 사용자 정의 효과와 함께 사용할 수 있도록 덮어쓸 수 있습니다.
* 이미지 효과는 opaque 그리기 패스 후, 또는 opaque & transparent 그리기 패스(기본적으로는 이쪽) 이후에 실행됩니다. 전자의 행동은 아주 간단해서, OnRenderImage 함수에ImageEffectOpaque 속성을 붙이는 것만으로 가능합니다. 
* 이 효과의 예는, Edge Detection effect를 참조하십시오.
* 이미지 효과는 같은 카메라에서 스택됩니다. 그냥 추가하기만 하면 작동합니다.

#### 안티알리아싱(Antialiasing)
* http://docs.unity3d.com/Manual/script-Antialiasing.html
* 하드웨어 지원 : Shader Model 3이 지원되어야 함
<img src="http://docs.unity3d.com/uploads/Main/AAComparison.png" width=600>

 
#### 블룸(Bloom)
* http://docs.unity3d.com/Manual/script-Bloom.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/ImageEffects/bloomAnamorphicFlares.png" width=600>
* http://docs.unity3d.com/Manual/script-BloomOptimized.html
<img src="http://docs.unity3d.com/uploads/Main/FxFastBloom.png" width=600>
 

#### 블룸과 렌즈 플레어(Bloom and Lens Flares)
* http://docs.unity3d.com/Manual/script-BloomAndFlares.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/ImageEffects/bloomAndFlaresExample2.png" width=600>

 
#### 블러(Blur)
* http://docs.unity3d.com/Manual/script-Blur.html (Now deprecated instead use Blur Optimized)
<img src="http://docs.unity3d.com/uploads/Main/FxBlur.png" width=600>

* http://docs.unity3d.com/Manual/script-BlurOptimized.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/Main/FxBlurOptimizedExample.png" width=600>

 

#### 카메라 모션 블러(Camera Motion Blur)
* http://docs.unity3d.com/Manual/script-CameraMotionBlur.html
* 하드웨어 호환성 : Shader Model 3 지원과 Depth textures를 지원해야 함
<img src="http://docs.unity3d.com/uploads/Main/MotionBlurExamplePassion.png" width=600>

* Motion Blur Filters
<img src="http://docs.unity3d.com/uploads/Main/LocalBlurExample2.png" width=600>

 
#### 색상 보정 곡선(Color Correction Curves)
* http://docs.unity3d.com/Manual/script-ColorCorrectionCurves.html
* 하드웨어 호환성 : Depth textures가 지원되어야 함
<img src="http://docs.unity3d.com/uploads/Main/noColorCorrection.png" width=600>
<img src="http://docs.unity3d.com/uploads/Main/saturationAndBlueCurve.png" width=600>
 

#### 색상 보정 램프 텍스처(Color Correction Ramp Texture)
* http://docs.unity3d.com/Manual/script-ColorCorrectionRamp.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/Main/FxColorCorr.png" width=600>

 
#### 색상 보정 룩업 텍스처(Color Correction Lookup Texture)
* http://docs.unity3d.com/Manual/script-ColorCorrectionLookup.html
* 하드웨어 호환성 : Pixel shader (3.0)이 지원되어야 함
* PC: NVIDIA cards since 2004 (GeForce 6), AMD cards since 2005 (Radeon X1300), Intel cards since 2006 (GMA X3000)
* Consoles : Xbox 360, PS3
<img src="http://docs.unity3d.com/uploads/Main/NeutralLutExample2.png" width=600>

 
 
#### 대비 강화(Contrast Enhance)
* http://docs.unity3d.com/Manual/script-ContrastEnhance.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/Main/ContrastEnhanceDisabled.png" width=600>
<img src="http://docs.unity3d.com/uploads/Main/ContrastEnhanceEnabled.png" width=600>
 
 

#### 스트레치 대비(Contrast Stretch)
* http://docs.unity3d.com/Manual/script-ContrastStretch.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/Main/FxNone.png" width=600>
<img src="http://docs.unity3d.com/uploads/Main/FxContrast1.png" width=600>
<img src="http://docs.unity3d.com/uploads/Main/FxContrast2.png" width=600>
  
 

#### 주름 음영(Crease Shading)
* http://docs.unity3d.com/Manual/script-CreaseShading.html
* 하드웨어 호환성 : Depth textures가 지원되어야 함
<img src="http://docs.unity3d.com/uploads/Main/CreaseExample.png" width=600>

 
 
#### 피사계 심도(Depth of Field)
* http://docs.unity3d.com/Manual/script-DepthOfField.html
* 하드웨어 호환성 : Shader Model 3 지원과 Depth textures를 지원해야 함
<img src="http://docs.unity3d.com/uploads/ImageEffects/DepthOfFieldScatter.png" width=600>

 
 
#### 에지 검출(Edge Detection)
* http://docs.unity3d.com/Manual/script-EdgeDetectEffect.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/Main/FxEdge.png" width=600>

 
 
#### 에지 검출 효과 노멀(Edge Detect Effect Normals)
* http://docs.unity3d.com/Manual/script-EdgeDetectEffectNormals.html
* 하드웨어 호환성 : Depth textures가 지원되어야 함
<img src="http://docs.unity3d.com/uploads/Main/EdgeDetectionExampleSciFiScene.png" width=600>

 
 
#### 물고기눈?(Fisheye)
* http://docs.unity3d.com/Manual/script-Fisheye.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/Main/FisheyeExample.png" width=600>

 

#### 글로벌 안개(Global Fog)
* http://docs.unity3d.com/Manual/script-GlobalFog.html
* 하드웨어 호환성 : Depth textures가 지원되어야 함
<img src="http://docs.unity3d.com/uploads/Main/GlobalFogExample.png" width=600>


 
#### 그레이스케일(Grayscale)
* http://docs.unity3d.com/Manual/script-Grayscale.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/Main/FxGrayscale.png" width=600>


 
#### 모션 블러(Motion Blur)
* http://docs.unity3d.com/Manual/script-MotionBlur.html
* 하드웨어 호환성 : Rendering to a texture를 지원해야 함. E.g. GeForce2, Radeon 7000 이상
<img src="http://docs.unity3d.com/uploads/Main/FxMotionBlur.png" width=600>

 
 
#### 노이즈와 그레인(Noise And Grain)
* http://docs.unity3d.com/Manual/script-NoiseAndGrain.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/ImageEffects/NoiseAndGrain.png" width=600>


 
#### 노이즈와 스크렛치(Noise And Sctratches)
* http://docs.unity3d.com/Manual/script-NoiseAndScratches.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/Main/FxNoise.png" width=600>


 
#### 스크린 오버레이(Screen Overlay)
* http://docs.unity3d.com/Manual/script-ScreenOverlay.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/Main/OverlayExample2.png" width=600>


 
#### 세피아 톤(Sepia Tone)
* http://docs.unity3d.com/Manual/script-SepiaTone.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/Main/FxSepia.png" width=600>


 
#### 썬 샤프트(Sun Shafts)
* http://docs.unity3d.com/Manual/script-SunShafts.html
* 하드웨어 호환성 : Depth textures가 지원되어야 함
<img src="http://docs.unity3d.com/uploads/ImageEffects/sunShaftsExample.png" width=600>

 
 
#### 스크린 스페이스 앰비언트 ??(Screen Space Ambient Obscurance)
* http://docs.unity3d.com/Manual/script-ScreenSpaceAmbientObscurance.html
* 하드웨어 호환성 : Shader Model 3 지원과 Depth textures를 지원해야 함
<img src="http://docs.unity3d.com/uploads/ImageEffects/WithoutAO.png" width=600>
<img src="http://docs.unity3d.com/uploads/ImageEffects/WithAO.png" width=600>
 
 
 
#### 스크린 스페이스 앰비언트 오클루전(Screen Space Ambient Occlusion)
* http://docs.unity3d.com/Manual/script-ScreenSpaceAmbientOcclusion.html
* 하드웨어 호환성 : Shader Model 3 지원과 Depth textures를 지원해야 함
<img src="http://docs.unity3d.com/uploads/Main/FxSSAO.png" width=600>
<img src="http://docs.unity3d.com/uploads/Main/FxNoSSAO.png" width=600>

 
 
#### 기울기 변화(Tilt Shift)
* http://docs.unity3d.com/Manual/script-TiltShiftHdr.html
* 하드웨어 지원 : Shader Model 3이 지원되어야 함
<img src="http://docs.unity3d.com/uploads/ImageEffects/TiltShiftField.png" width=600>
<img src="http://docs.unity3d.com/uploads/ImageEffects/TiltShiftIris.png" width=600>
 
 
 
#### 톤매핑(Tonemapping)
* http://docs.unity3d.com/Manual/script-Tonemapping.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/ImageEffects/Photographics.png" width=600>
<img src="http://docs.unity3d.com/uploads/ImageEffects/Photographics2.png" width=600>
 
 

#### 빙빙돌기(Twirl)
* http://docs.unity3d.com/Manual/script-Twirl.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/Main/FxTwirl.png" width=600>

 
 
#### 비네팅과 크로마틱 애버레이션(Vignetting and Chromatic Aberration)
* http://docs.unity3d.com/Manual/script-VignettingAndChromaticAberration.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/ImageEffects/VignetteExample.png" width=600>
<img src="http://docs.unity3d.com/uploads/Main/AberrationExample.png" width=600>


 
#### 소용돌이(Vortex)
* http://docs.unity3d.com/Manual/script-Vortex.html
* 하드웨어 지원 : 모든 하드웨어에서 실행됨
<img src="http://docs.unity3d.com/uploads/Main/FxVortex.png" width=600>
