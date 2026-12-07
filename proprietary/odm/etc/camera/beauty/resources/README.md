# resources配置文件说明
## 1. 配置文件组织
```
resources
    ├─Version.txt
    ├─kernel
    ├─model
    ├─render        // 效果配置
    │    ├─GlobalConfig.json
    │    ├─BuildIn
    │    ├─Config
    │    ├─Effect   // 效果配置
    │    │    ├─0_ExtraOption           // 效果程度自定义配置
    │    │    │    ├─mode_native.json
    │    │    │    └─mode_...
    │    │    ├─5_DLRetouch
    │    │    ├─...
    │    │    ├─80_ScorchedFace         // 内部效果配置, 勿修改
    │    │    ├─effect_mode_native.json // SDK接口加载的配置文件: 质感模式
    │    │    ├─effect_mode_...
    ├─truesight_config_native.json      // SDK Fusion接口加载的配置文件: 质感模式
    ├─truesight_config_...
    ├─truesight_param_debug.json        // debug配置
    └─TStools_default_param.json        // TStools仿真、压测case与效果参数配置
```


## 2. 自定义效果程度
### 2.1 如何确定相机某个模式使用的自定义程度配置文件
以质感模式为例，项目约定加载使用的配置文件为effect_mode_native.json，打开effect_mode_native.json文件，可看到文件中配置使用的效果程度自定义配置文件：
```
{
  "##": "质感(默认)模式",
  "Type": "EffectCategory",
  "TrueSight": [
    {
      "ExtraOptionPath": "0_ExtraOption/mode_native.json"
    },
    ...
  ]
}
```
通常地，0_ExtraOption目录下的配置文件会注释说明用以哪个(些)模式下。

### 2.2 可自定义配置的内容
```
{
  "##": "默认(质感)模式-效果额外选项配置(目前仅参数)",
  "Type": "EffectExtraOption",
  "NormalList": {
    "All": [10103, 300, 301, 10301, 232, 203, 212, 227, 204, 228, 205, 213, 202],
    "Capture": [10200]
  },
  "FixValueList": {// 固定程度值
    "All": [],
    "Preview": [],
    "Capture": []
  },
  "MappingList": [// 程度映射, 一根滑竿对应多个效果
    {
      "SrcFlag": 1,
      "Preview": [],
      "Capture": []
    },
    {
      "##": "肤色调整",
      "SrcFlag": 10,
      "All": [],
      "Capture": []
    }
  ]
}
```


### 2.3 配置固定程度值
```
"FixValueList": {
  "All": [// 适用于预览与拍照
    {
      "Flag": 304,
      "value": 0
    }
  ],
  "Preview": [// 只适用于预览
    {
      "Flag": 4,     // 效果flag
      "value": 0.4,  // 程度值
      "DegreeParam": {
        "FemaleFactor": 1,   // 女性程度系数
        "MaleFactor": 0.5,   // 男性程度系数
        "ChildFactor": 1,   // 少年程度系数
        "YouthFactor": 1,
        "ElderlyFactor": 1,
        "OlderFactor": 1    // 老年程度系数
      }
    }
  ],
  "Capture": [// 只适用于拍照
    {
      "Flag": 4,
      "value": 0.45,
      "DegreeParam": {
        "FemaleFactor": 1,
        "MaleFactor": 0.5,
        "ChildFactor": 1,
        "YouthFactor": 1,
        "ElderlyFactor": 1,
        "OlderFactor": 1
      }
    }
  ]
}
```
程度值固定的效果通过"FixValueList"配置，"All"生效于预览与拍照，"Preview"只生效于预览，"Capture"只生效于拍照。"Flag"为效果flag值，"value"配置为期望的固定程度值。
"DegreeParam"为性别年龄分段的程度系数。实际生效的程度为"value"配置程度值 * 系数，如以上配置，拍照亮眼的男性生效程度为：0.45 * 0.5。

### 2.4 配置程度映射与滑竿对应的效果
```
"MappingList": [
  {
    "##": "肤色调整",
    "SrcFlag": 10,       // 响应的UI滑竿
    "All": [
      {
        "##": "肤色调整",
        "Flag": 10,
        "UIValue": [
          0,
          1
        ],
        "EffectValue": [
          0,
          0.7
        ]
      }
    ],
    "Capture": [
      {
        "##": "AI-面部肤色统一",
        "Flag": 10255,
        "UIValue": [
          0,
          0.4,
          1
        ],
        "EffectValue": [
          0,
          0.6,
          0.7
        ],
        "DegreeParam": {
          "FemaleFactor": 1,
          "MaleFactor": 1,
          "ChildFactor": 1,
          "YouthFactor": 1,
          "ElderlyFactor": 1,
          "OlderFactor": 1
        }
      },
      {
        "##": "传统身体肤色统一",
        "Flag": 10000,
        "UIValue": [
          0,
          0.01,
          1
        ],
        "EffectValue": [
          0,
          0.25,
          0.25
        ]
      }
    ]
  }
```
MappingList用来配置UI程度与实际生效程度的映射关系及UI一根滑竿对应多个效果。SrcFlag用来配置要响应的UI的滑竿，All/Preview/Capture为要响应的效果列表。与FixValueList相同，"All"生效于预览与拍照，"Preview"只生效于预览，"Capture"只生效于拍照。"Flag"为效果flag，UIValue与EffectValue为UI程度值与实际生效值的映射关系，如UIValue[0, 0.4, 1], EffectValue[0, 0.6, 0.7]表示UI为0时，效果程度为0；UI为0.4时，效果程度为0.6；UI0.4到1.0时，对应效果0.6到0.7。

## 附效果flag值
```
enum ParameterFlag {
    // 美颜相关0-99
    kParameterFlag_Spotless = 0,                         // 传统祛斑祛痘:       0.0-1.0
    kParameterFlag_FaceRetouch = 1,                      // 面部美颜(磨皮):     0.0-1.0
    kParameterFlag_BrightEye = 4,                        // 亮眼调整:          0.0-1.0
    kParameterFlag_LightenPouch = 5,                     // 淡化黑眼圈:        0.0-1.0
    kParameterFlag_Rhytidectomy = 6,                     // 祛法令纹:          0.0-1.0
    kParameterFlag_FaceStereoShadow = 8,                 // 五官立体-阴影:     0.0-1.0
    kParameterFlag_SkinToneMapping = 10,                 // 肤色映射:          0.0-1.0

    // 面部美型200-299
    kParameterFlag_FaceLift = 200,                       // 瘦脸调整:               整个脸部向内瘦，脸颊⾄下巴瘦的程度更强，0.0-0.1表示瘦的程度
    kParameterFlag_FacialRefine_EyeZoom = 201,           // 面部调整-眼部:           眼睛的放大和缩小, 0.0-0.5表示调小, 0.5表示不做, 0.5-1.0表示调大
    kParameterFlag_FacialRefine_HairLine = 202,          // 面部调整-发际线:         发际线调整，0.0-0.5表示上调，0.5表示不做，0.5-1.0表示下调
    kParameterFlag_FacialRefine_Nose = 203,              // 面部调整-鼻子:           鼻子的放大和缩小，0.0-0.5表示调大, 0.5表示不做, 0.5-1.0表示调小
    kParameterFlag_FacialRefine_CheekBone = 204,         // 面部调整-颧骨:           颧⻣调整，0.0-0.5表示内收，0.5表示不做，0.5-1.0表示外扩
    kParameterFlag_FacialRefine_Chin = 205,              // 面部调整-下巴:           下巴的⾼度调整，0.0-0.5表示缩短，0.5表示不做，0.5-1.0表示拉⻓
    kParameterFlag_FacialRefine_NoseTip = 212,           // 面部调整-鼻尖调整:        ⿐尖的调整，0.0-0.5表示放⼤，0.5表示不做，0.5-1.0表示缩⼩
    kParameterFlag_FacialRefine_MouthSize = 213,         // 面部调整-嘴巴大小:        嘴巴的放⼤和缩⼩，0.0-0.5表示调⼩，0.5表示不做，0.5-1.0表示调⼤
    kParameterFlag_HeadNarrow = 222,                     // 缩头调整:                整个头部的缩⼩，0.0-0.1表示缩⼩程度
    kParameterFlag_FacialRefine_Temple = 227,            // 面部调整-太阳穴:          太阳⽳调整，0.0-0.5表示内收，0.5表示不做，0.5-1.0表示外扩
    kParameterFlag_FacialRefine_Jaw = 228,               // 面部调整-下颌:            下颌调整，0.0-0.5表示变宽，0.5表示不做，0.5-1.0表示变窄
    kParameterFlag_FacialRefine_SkullEnhance = 232,      // 面部调整-颅顶增高:         颅顶增高，0.0-0.1表示增高程度

    // 滤镜透明度相关300-
    kParameterFlag_FilterAlpha = 300,                    // 妆容内滤镜透明度:      0.0-1.0
    kParameterFlag_MakeupFilterAlpha = 301,              // 妆容透明度调整:        0.0-1.0
    kParameterFlag_SkinToneAlpha = 302,                  // 肤色透明度调整:        0.0-1.0
    kParameterFlag_ColorToneAlpha = 304,                 // 全局颜色透明度调整:     0.0-1.0
    kParameterFlag_LightAlpha = 305,                     // 全图打光透明度:        0.0-1.0

    /// 仅针对拍后
    kParameterFlag_FaceRetouch_Skintone = 10000,            // 肤色统一: 0.0-1.0; unify skin tone: 0.0-1.0
    kParameterFlag_FaceRetouch_Retouch = 10001,             // FaceRetouch美颜程度(目前只能拍后)
    kParameterFlag_E2E_RemoveNevus = 10200,                 // 拍后：祛除痣； Captured image: mole removal: 0.0 means off, 1.0 means on
    kParameterFlag_BlackHead = 10201,                       // 拍后：祛黑头:  Captured image: black head: 0.0-1.0
    kParameterFlag_Magic_MakeupGenderMaleDegree = 10301,    // 男生是否开启妆容；whether to enable makeup effect on male: 0.0 means off, 1.0 means on

    kParameterFlag_SkinUnify = 10250,                       // 拍后：ai匀肤； Captured image: Ai FaceRetouch : 0.0 means off, 1.0 means on
    kParameterFlag_E2Ewrinkle = 10252,                      // 拍后：ai去纹； Captured image: Ai remove wrinkle: 0.0 means off, 1.0 means on
    kParameterFlag_E2Egrease = 10253,                       // 拍后：ai祛油光； Captured image: Ai remove grease: 0.0 means off, 1.0 means on
    kParameterFlag_E2Eneckline = 10254,                     // 拍后：ai祛颈纹； Captured image: Ai remove neckline: 0.0 means off, 1.0 means on
    kParameterFlag_E2Eskintuner = 10255,                    // 拍后：ai肤色统一； Captured image: Ai skin tuner: 0.0 means off, 1.0 means on
    kParameterFlag_E2Eacne = 10256,                         // 拍后：ai祛斑祛痘
    kParameterFlag_E2Eeyebrow = 10257,                      // 拍后：ai眉毛去杂乱
    kParameterFlag_E2EWrinkle_Forehead = 10258,             // ai祛纹-抬头纹
    kParameterFlag_E2EWrinkle_EyeLine = 10259,              // ai祛纹-眼周纹
    kParameterFlag_E2EWrinkle_Legal = 10260,                // ai祛纹-法令纹
    kParameterFlag_E2EWrinkle_DarkCircle = 10261,           // ai祛纹-黑眼圈

    // 后置单个滑杆控制
    kParameterFlag_UniqueSlider = 20000,                     // 统一滑杆控制:       0.0-1.0
};
```