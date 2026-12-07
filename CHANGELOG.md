## [2.19.6](https://github.com/mastergo-design/plugin-typings/compare/v2.19.5...v2.19.6) (2026-12-07)


### Bug Fixes

* overrideState/textState 改为可写（补 setter 语义说明） ([b9f6722](https://github.com/mastergo-design/plugin-typings/commit/b9f672218f3acb16235d64f31a8e58779b438a2a))


### Features

* add TeamLibraryItem.documentId and getTeamLibraryComponentByKeyAsync typings ([a29cb59](https://github.com/mastergo-design/plugin-typings/commit/a29cb59299db323a8397a87d29ef61c4e536ac14))
* 实例覆盖位掩码与按类别重置的类型声明 ([9fe36a2](https://github.com/mastergo-design/plugin-typings/commit/9fe36a2615505651bf1bfd018d73ed8e3026c654))



## [2.19.5](https://github.com/mastergo-design/plugin-typings/compare/v2.19.4...v2.19.5) (2026-11-19)


### Bug Fixes

* remove duplicate variablemodechange declaration from auto-merge ([fe66f79](https://github.com/mastergo-design/plugin-typings/commit/fe66f79df40a98239585820fd98153aee850cf0e))


### Features

* **typings:** 原型交互 reactions 增量读写（addReaction / updateReaction / removeReaction）与可写 setter ([7028057](https://github.com/mastergo-design/plugin-typings/commit/7028057fb87656c76805a1d4dba6e04cd146d558))
* **typings:** 页面流程起点 flowStartingPoints 可写与 addFlowStartingPoint ([7028057](https://github.com/mastergo-design/plugin-typings/commit/7028057fb87656c76805a1d4dba6e04cd146d558))
* **typings:** support gradient stop variable references ([3499bda](https://github.com/mastergo-design/plugin-typings/commit/3499bdab47a9843165e7236c41c3a2f745942265))
* **typings:** support resolved variable values in getVariables ([e8b4250](https://github.com/mastergo-design/plugin-typings/commit/e8b4250a1ca84e6b27e0ffab3333c407019f6ebf))
* **typings:** 变量 resolve 一期/二期类型 + variablemodechange 事件 ([d633630](https://github.com/mastergo-design/plugin-typings/commit/d633630387602f4f1bfd66f11092c0ac65c94afb))
* **typings:** 新增图层级变量最终值与 variablemodechange 事件 ([bd88985](https://github.com/mastergo-design/plugin-typings/commit/bd88985abfd170e6557570ce7b2e02ab2b802bac))



## [2.19.4](https://github.com/mastergo-design/plugin-typings/compare/v2.19.3...v2.19.4) (2026-10-10)


### Bug Fixes

* **typings:** 修正 textContentStyleId 的选中态说明 ([deb265d](https://github.com/mastergo-design/plugin-typings/commit/deb265d0e81e636d2985c04c9f151cad580a4efe))



## [2.19.3](https://github.com/mastergo-design/plugin-typings/compare/v2.19.2...v2.19.3) (2026-10-10)


### Features

* **typings:** support textContent in layer text properties ([2bb37a1](https://github.com/mastergo-design/plugin-typings/commit/2bb37a15a72497ee60b07cf62ea58b15ead5f8e9))
* **typings:** 补充 TextNode 的 textStyleId 与 textContentStyleId ([02687c1](https://github.com/mastergo-design/plugin-typings/commit/02687c139e7c2dc58e87381d8fc1eb30171fff69))



## [2.19.2](https://github.com/mastergo-design/plugin-typings/compare/v2.19.1...v2.19.2) (2026-09-07)


### Bug Fixes

* **plugin:** expose published component frame name ([cb1c8e5](https://github.com/mastergo-design/plugin-typings/commit/cb1c8e5666be194d0fea3064132f3b6ba50f44e6))
* **typings:** mark setVariableValue as asynchronous ([bdf8b4d](https://github.com/mastergo-design/plugin-typings/commit/bdf8b4d1b536a74a157b4e147dc7bb42fba2905f))
* **typings:** support text decoration in text variables ([6b1c420](https://github.com/mastergo-design/plugin-typings/commit/6b1c420580c005d9496d470e65a3366751e0eeb1))


### Features

* add page root container info API type ([6bd8f57](https://github.com/mastergo-design/plugin-typings/commit/6bd8f57de6054eb6a079c403a4d8a81e2ae26a54))
* **plugin-api:** add current page export typings ([be9b883](https://github.com/mastergo-design/plugin-typings/commit/be9b883f1b6baf23eaa511ccab6c8828ebda9373))
* **plugin:** add published team library typings ([00e8795](https://github.com/mastergo-design/plugin-typings/commit/00e87957b3a08f1917406193cb00b6b2b4fb2b7e))
* **plugin:** expose style collection metadata ([3cfc636](https://github.com/mastergo-design/plugin-typings/commit/3cfc636f5636467c54a9516befd85af2ad13341e))
* **typings:** support text case and OpenType features in text variables ([10da55b](https://github.com/mastergo-design/plugin-typings/commit/10da55b579bf63a570860f7d59b9e850433aee13))



## [2.19.1](https://github.com/mastergo-design/plugin-typings/compare/v2.19.0...v2.19.1) (2026-08-10)


### Features

* **typings:** Effect/Paint 新增 ReferenceEffect/ReferencePaint 引用型变体 ([9eb5822](https://github.com/mastergo-design/plugin-typings/commit/9eb58229ef8f14d0b6c31d1fba315a1237109aef))
* **typings:** TeamLibrary 暴露组件 properties/textNodeNames 与样式 values ([835c76a](https://github.com/mastergo-design/plugin-typings/commit/835c76a84c0222313fa0e9b813aa055977393e66))
* **typings:** TeamLibraryStyle 新增 codeSyntax 字段 ([755c0bd](https://github.com/mastergo-design/plugin-typings/commit/755c0bde6317252a159c17d497777d8cddcfde10))



# [2.19.0](https://github.com/mastergo-design/plugin-typings/compare/v2.18.5...v2.19.0) (2026-07-20)


### Features

* add UIAPI.setCloseConfirm for plugin close confirm ([2e800c4](https://github.com/mastergo-design/plugin-typings/commit/2e800c4dee7c83825c0b9cb3ca379528b526c4aa))
* **plugin.d.ts:** add collectionId and collectionName to style type ([44a455b](https://github.com/mastergo-design/plugin-typings/commit/44a455b4488dd2a1b8360b4d516055d9fb650cd8))
* **typings:** add layer variable mode related APIs and types ([7196425](https://github.com/mastergo-design/plugin-typings/commit/7196425ed85846bd791809b7213503913e52cee1))



## [2.18.4](https://github.com/mastergo-design/plugin-typings/compare/v2.18.1...v2.18.4) (2026-06-17)


### Features

* 修改版本号 ([d10347e](https://github.com/mastergo-design/plugin-typings/commit/d10347e4acaf7645ddf588d915f293440278fac6))
* add getComponentListVal method and ComponentItemVal type ([a3f3bf4](https://github.com/mastergo-design/plugin-typings/commit/a3f3bf4351fbdd9c50f198753c27ea161996e1b6))
* **types:** add WebSocket API type definitions ([9f7ee75](https://github.com/mastergo-design/plugin-typings/commit/9f7ee7543ef4959620cb2f36f39f6ab0df59b8fe))



## [2.18.1](https://github.com/mastergo-design/plugin-typings/compare/v2.18.0...v2.18.1) (2026-06-05)


### Features

* add two new utility API methods ([40909a1](https://github.com/mastergo-design/plugin-typings/commit/40909a17095eac821429e8fb061df736c23970ae))
* **typings:** add resize method to global plugin types ([bedb2bb](https://github.com/mastergo-design/plugin-typings/commit/bedb2bb05ba61013f38c937d57f23a7ad727fddb))



# [2.18.0](https://github.com/mastergo-design/plugin-typings/compare/v2.17.0...v2.18.0) (2026-05-28)


### Features

* 增加智能容器类型 ([0e2877e](https://github.com/mastergo-design/plugin-typings/commit/0e2877e09449ec7ab034d65ba9b85331c0ed49a8))



# [2.17.0](https://github.com/mastergo-design/plugin-typings/compare/v2.16.1...v2.17.0) (2026-05-25)


### Features

* add full variable and collection API support ([3cdffb0](https://github.com/mastergo-design/plugin-typings/commit/3cdffb000c95a88da1752916f7e26c731c271884))



## [2.16.1](https://github.com/mastergo-design/plugin-typings/compare/v2.16.0...v2.16.1) (2026-05-19)


### Features

* 补充 textAutoResize 枚举值 ([5e62e11](https://github.com/mastergo-design/plugin-typings/commit/5e62e11bc40c81238b12b891ec5a1dddb434d112))



# [2.14.0-beta.0](https://github.com/mastergo-design/plugin-typings/compare/v2.11.0...v2.14.0-beta.0) (2026-04-29)


### Features

* 更新发布工作流 ([515f58c](https://github.com/mastergo-design/plugin-typings/commit/515f58c115e14f1ea88e110fffecc3e5aca95a35))
* 更新发布工作流 ([35122b3](https://github.com/mastergo-design/plugin-typings/commit/35122b3432501cc803b6f1f6a813e9e34fafca8d))
* 升级依赖 ([38a2603](https://github.com/mastergo-design/plugin-typings/commit/38a26038482491448b0d72e0dbc03d4a8dfc6451))
* 升级依赖版本 ([0403005](https://github.com/mastergo-design/plugin-typings/commit/040300522eb8392fc7c3f44e57f02ee5f0bcae45))
* 私有化增加导出多个图层对应的api ([a606164](https://github.com/mastergo-design/plugin-typings/commit/a6061645c76ae29394162f5d303e3986d15c4916))
* 修改流水线 ([fde2cc6](https://github.com/mastergo-design/plugin-typings/commit/fde2cc639456b3a26a6c4066d28ca7a938bab83c))
* 修改流水线 ([a5b6031](https://github.com/mastergo-design/plugin-typings/commit/a5b6031cebdeb25341da38ce4a2ac08fa6e9abf8))
* 修改流水线 ([09e9c13](https://github.com/mastergo-design/plugin-typings/commit/09e9c1327e31a43c8f73c68a13ca73c24059f371))
* 修改流水线 ([32a7381](https://github.com/mastergo-design/plugin-typings/commit/32a7381294abab1ec91b1e5827f50e655e96ce6f))
* 修改流水线 ([2027a93](https://github.com/mastergo-design/plugin-typings/commit/2027a93d8fdca5c619578f1dea0864defa01581b))
* 修改流水线 ([5a98f5e](https://github.com/mastergo-design/plugin-typings/commit/5a98f5eceb45c2f109a0060e6905032a0bb49b3f))
* 修改文件后缀名 ([ead271c](https://github.com/mastergo-design/plugin-typings/commit/ead271c84633c6b1543ded9424fff6246fce9f78))
* 修正lock文件中的源 ([82458a5](https://github.com/mastergo-design/plugin-typings/commit/82458a51f5d467cb62eef57c486eca184aaa5a47))
* 增加exportPng api ([f44f079](https://github.com/mastergo-design/plugin-typings/commit/f44f079836d7b3e32571290e5be99fa5941cb19b))



# [2.16.0](https://github.com/mastergo-design/plugin-typings/compare/v2.11.0...v2.16.0) (2026-05-19)
# [2.14.0-beta.0](https://github.com/mastergo-design/plugin-typings/compare/v2.11.0...v2.14.0-beta.0) (2026-04-29)


### Features

* 更新发布工作流 ([515f58c](https://github.com/mastergo-design/plugin-typings/commit/515f58c115e14f1ea88e110fffecc3e5aca95a35))
* 更新发布工作流 ([35122b3](https://github.com/mastergo-design/plugin-typings/commit/35122b3432501cc803b6f1f6a813e9e34fafca8d))
* 升级依赖 ([38a2603](https://github.com/mastergo-design/plugin-typings/commit/38a26038482491448b0d72e0dbc03d4a8dfc6451))
* 升级依赖版本 ([0403005](https://github.com/mastergo-design/plugin-typings/commit/040300522eb8392fc7c3f44e57f02ee5f0bcae45))
* 私有化增加导出多个图层对应的api ([a606164](https://github.com/mastergo-design/plugin-typings/commit/a6061645c76ae29394162f5d303e3986d15c4916))
* 修改流水线 ([fde2cc6](https://github.com/mastergo-design/plugin-typings/commit/fde2cc639456b3a26a6c4066d28ca7a938bab83c))
* 修改流水线 ([a5b6031](https://github.com/mastergo-design/plugin-typings/commit/a5b6031cebdeb25341da38ce4a2ac08fa6e9abf8))
* 修改流水线 ([09e9c13](https://github.com/mastergo-design/plugin-typings/commit/09e9c1327e31a43c8f73c68a13ca73c24059f371))
* 修改流水线 ([32a7381](https://github.com/mastergo-design/plugin-typings/commit/32a7381294abab1ec91b1e5827f50e655e96ce6f))
* 修改流水线 ([2027a93](https://github.com/mastergo-design/plugin-typings/commit/2027a93d8fdca5c619578f1dea0864defa01581b))
* 修改流水线 ([5a98f5e](https://github.com/mastergo-design/plugin-typings/commit/5a98f5eceb45c2f109a0060e6905032a0bb49b3f))
* 修改文件后缀名 ([ead271c](https://github.com/mastergo-design/plugin-typings/commit/ead271c84633c6b1543ded9424fff6246fce9f78))
* 修正lock文件中的源 ([82458a5](https://github.com/mastergo-design/plugin-typings/commit/82458a51f5d467cb62eef57c486eca184aaa5a47))
* 增加exportPng api ([f44f079](https://github.com/mastergo-design/plugin-typings/commit/f44f079836d7b3e32571290e5be99fa5941cb19b))



# [2.11.0](https://github.com/mastergo-design/plugin-typings/compare/v2.10.0...v2.11.0) (2026-01-19)


### Bug Fixes

* 纠正大小写 ([af410f5](https://github.com/mastergo-design/plugin-typings/commit/af410f5a7f0df448805ac22da665edf7c6e21448))


### Features

* 补充特效ts ([d438006](https://github.com/mastergo-design/plugin-typings/commit/d438006ed4f9c18c5eb50a9ec52dc69fe95c5502))



# [2.10.0](https://github.com/mastergo-design/plugin-typings/compare/v2.9.1-beta.5...v2.10.0) (2025-12-04)


### Features

* 修改ts类型 ([aa491c3](https://github.com/mastergo-design/plugin-typings/commit/aa491c3cd82a07d2a259bbc791d405e851daca60))
* 增加获取研发模式样式api ([7e23688](https://github.com/mastergo-design/plugin-typings/commit/7e23688518d4ba79795dfb51ab5337aac8a24e4c))



## [2.9.1-beta.5](https://github.com/mastergo-design/plugin-typings/compare/v2.9.1-beta.1...v2.9.1-beta.5) (2025-11-06)



## [2.9.1-beta.1](https://github.com/mastergo-design/plugin-typings/compare/v2.9.1-beta.0...v2.9.1-beta.1) (2025-11-06)


### Bug Fixes

* 组件实例添加别名字段以及插槽信息 ([07c32f5](https://github.com/mastergo-design/plugin-typings/commit/07c32f538dd9b004f5fbfb90e679d1fe8bacb537))



## [2.9.1-beta.0](https://github.com/mastergo-design/plugin-typings/compare/v2.9.0...v2.9.1-beta.0) (2025-08-27)


### Features

* dsl type ([100b6c4](https://github.com/mastergo-design/plugin-typings/commit/100b6c446420b5b9963d4d5e2af1157c09a2a494))



# [2.9.0](https://github.com/mastergo-design/plugin-typings/compare/v2.8.5-beta.0...v2.9.0) (2025-08-26)


### Features

* add type definition ([b3c3369](https://github.com/mastergo-design/plugin-typings/commit/b3c3369dacd916fc2d59a441ca659d95a66ccf2e))



## [2.8.5-beta.0](https://github.com/mastergo-design/plugin-typings/compare/v2.8.4-beta.0...v2.8.5-beta.0) (2025-08-04)


### Bug Fixes

* typo snippetgen ([2a5f828](https://github.com/mastergo-design/plugin-typings/commit/2a5f828e36062e002752b205c584378b8c6ffbac))



## [2.8.4-beta.0](https://github.com/mastergo-design/plugin-typings/compare/v2.8.3-beta.0...v2.8.4-beta.0) (2025-07-24)


### Features

* 新增 ComponentSetUkey ([ecfbc37](https://github.com/mastergo-design/plugin-typings/commit/ecfbc373d1dbf5254b6b35fb94378ee604c7a9cf))



## [2.8.3-beta.0](https://github.com/mastergo-design/plugin-typings/compare/v2.8.2...v2.8.3-beta.0) (2025-06-05)


### Features

* **getnodebyid 增加泛型:** 增加泛型,提高ts代码体验 ([899c65e](https://github.com/mastergo-design/plugin-typings/commit/899c65efd576546e7f783e559855c28f7bb6f66e))
* support snipptegen plugin ([0b557c3](https://github.com/mastergo-design/plugin-typings/commit/0b557c3dcf0c8388331bad8c1ef3e3bb31f1286e))



## [2.8.2](https://github.com/mastergo-design/plugin-typings/compare/v2.8.2-beta.0...v2.8.2) (2025-05-26)


### Features

* **support mode:** 新增 mode 字段用于判断插件当前运行的模式 ([#95](https://github.com/mastergo-design/plugin-typings/issues/95)) ([036b22a](https://github.com/mastergo-design/plugin-typings/commit/036b22adff9617bb72e15c4710882033f32900df))



## [2.8.2-beta.0](https://github.com/mastergo-design/plugin-typings/compare/v2.8.1-beta.0...v2.8.2-beta.0) (2025-03-14)


### Bug Fixes

* radius 相关接口类型声明不全面 ([#94](https://github.com/mastergo-design/plugin-typings/issues/94)) ([a25cd97](https://github.com/mastergo-design/plugin-typings/commit/a25cd974a610f7de1bb0360b151a007a8c09f946))



## [2.8.1-beta.0](https://github.com/mastergo-design/plugin-typings/compare/v2.8.0...v2.8.1-beta.0) (2025-03-04)


### Features

* dsl 支持获取 font shorthand property，支持获取 effect 相关属性 ([#93](https://github.com/mastergo-design/plugin-typings/issues/93)) ([ebc0c80](https://github.com/mastergo-design/plugin-typings/commit/ebc0c80db5a1a5c2c0bca98a8bc52d4ab7d66c41))



# [2.8.0](https://github.com/mastergo-design/plugin-typings/compare/v2.8.0-beta.4...v2.8.0) (2025-02-25)



# [2.8.0-beta.4](https://github.com/mastergo-design/plugin-typings/compare/v2.8.0-beta.3...v2.8.0-beta.4) (2025-02-18)


### Features

* disabled createStyleRef and support edit component prop alias ([#92](https://github.com/mastergo-design/plugin-typings/issues/92)) ([851a886](https://github.com/mastergo-design/plugin-typings/commit/851a886ec5608ac8e4a3cf76da6cc346e3864e20))



# [2.8.0-beta.3](https://github.com/mastergo-design/plugin-typings/compare/v2.8.0-beta.2...v2.8.0-beta.3) (2025-01-21)


### Bug Fixes

* 精简接口 ([#91](https://github.com/mastergo-design/plugin-typings/issues/91)) ([a950706](https://github.com/mastergo-design/plugin-typings/commit/a95070607c64fb981a54f39fb6ad6ba33f1f9297))



# [2.8.0-beta.2](https://github.com/mastergo-design/plugin-typings/compare/v2.8.0-beta.1...v2.8.0-beta.2) (2025-01-17)



# [2.8.0-beta.1](https://github.com/mastergo-design/plugin-typings/compare/v2.8.0-beta.0...v2.8.0-beta.1) (2025-01-17)



# [2.8.0-beta.0](https://github.com/mastergo-design/plugin-typings/compare/v2.7.0...v2.8.0-beta.0) (2025-01-02)


### Features

* support DSM/ReadyForDev/Confirm/Prompt API ([#89](https://github.com/mastergo-design/plugin-typings/issues/89)) ([62dd2bf](https://github.com/mastergo-design/plugin-typings/commit/62dd2bfe768cc8f04fd1b097ad7508ef17695d9b))



# [2.7.0](https://github.com/mastergo-design/plugin-typings/compare/v2.5.0...v2.7.0) (2024-12-18)


### Features

* update effect props ([#85](https://github.com/mastergo-design/plugin-typings/issues/85)) ([71392d7](https://github.com/mastergo-design/plugin-typings/commit/71392d75dddacac312868084f8ce22eb45e9c665))
* 支持字体来源以及字段本地化名称 ([#84](https://github.com/mastergo-design/plugin-typings/issues/84)) ([41dc7ec](https://github.com/mastergo-design/plugin-typings/commit/41dc7ec873b26e19fd6dfef80890a32f9c748d91))



# [2.5.0](https://github.com/mastergo-design/plugin-typings/compare/v2.4.0...v2.5.0) (2024-07-08)


### Features

* 最大最小值 ([a0ca485](https://github.com/mastergo-design/plugin-typings/commit/a0ca485eac8d49061dcbb35ce93b75d8bf6e9558))



# [2.4.0](https://github.com/mastergo-design/plugin-typings/compare/v2.3.0...v2.4.0) (2024-04-25)


### Features

* 自动布局补充字段 ([495e3a8](https://github.com/mastergo-design/plugin-typings/commit/495e3a8c7f208b81fad659230a092acb93b65c30))



# [2.3.0](https://github.com/mastergo-design/plugin-typings/compare/v2.2.0...v2.3.0) (2024-01-31)


### Features

* 团队库增加组件的cover和宽高 ([1eb2855](https://github.com/mastergo-design/plugin-typings/commit/1eb28555e1dd63b4c830f66ba7d21dfda471b613))
* 增加等比缩放系数 ([5afbaf4](https://github.com/mastergo-design/plugin-typings/commit/5afbaf45a9e587eb2a8c5b60fe4a5db111368746))



# [2.2.0](https://github.com/mastergo-design/plugin-typings/compare/v2.0.0...v2.2.0) (2023-11-22)


### Features

* 文字分段样式增加fillStyleId ([f508d08](https://github.com/mastergo-design/plugin-typings/commit/f508d08096a16bce33c37d90f01cba13d0fe0dfe))



# [2.1.0](https://github.com/mastergo-design/plugin-typings/compare/v2.0.0...v2.1.0) (2023-10-12)


### Features

* 更新pkg ([f708fc7](https://github.com/mastergo-design/plugin-typings/commit/f708fc79d7b590e8a79b3bcd6a064be4cb53ef1a))
* saveVersionHistoryAsync增加标题参数 ([1fef69d](https://github.com/mastergo-design/plugin-typings/commit/1fef69db64abe6f12e09a4996db31bb0db9f8353))



# [2.0.0](https://github.com/mastergo-design/plugin-typings/compare/v1.21.0...v2.0.0) (2023-09-25)


### Bug Fixes

* 修改接口 ([50c9d6f](https://github.com/mastergo-design/plugin-typings/commit/50c9d6f1ad1f7290f62009f7c4f672b8f7f1ad81))


### Features

* 插件API支持SECTION类型 ([ae02af9](https://github.com/mastergo-design/plugin-typings/commit/ae02af932b90ca770e343a5f1bad7abb48fe90df))
* 全局增加createSection的接口 ([da713b1](https://github.com/mastergo-design/plugin-typings/commit/da713b18c1994ecbe576c75a19e67ba7edda6e46))
* 新增组件集属性别名相关方法/画布在整个窗口中的位置 ([5b212c9](https://github.com/mastergo-design/plugin-typings/commit/5b212c943c7d0c2afb92fcad1433e70733fa43d2))



# [1.21.0](https://github.com/mastergo-design/plugin-typings/compare/v1.19.0...v1.21.0) (2023-07-06)


### Bug Fixes

* 补充paint的name字段 ([217c68e](https://github.com/mastergo-design/plugin-typings/commit/217c68efdcd1a3e6d0d0d07c3fd024794563751b))
* opaque图层禁止修改相对矩阵 ([fb634b1](https://github.com/mastergo-design/plugin-typings/commit/fb634b1eb77d7df2f5d1eeb98bd53888586b0daa))


### Features

* 添加轮廓蒙层和是否可视属性，文本支持省略 ([89414ad](https://github.com/mastergo-design/plugin-typings/commit/89414ad67f398dd44055172b1d0f9ff47693b1d6))
* 增加pluginId ([321db49](https://github.com/mastergo-design/plugin-typings/commit/321db497ff6da8f2802bab2f5ea1c5e3f3a1fc76))
* document增加id ([d2bfdff](https://github.com/mastergo-design/plugin-typings/commit/d2bfdff8451eea4c09a757b6d01fec0c37f73e6f))



# [1.20.0](https://github.com/mastergo-design/plugin-typings/compare/v1.19.0...v1.20.0) (2023-04-27)


### Bug Fixes

* 补充paint的name字段 ([217c68e](https://github.com/mastergo-design/plugin-typings/commit/217c68efdcd1a3e6d0d0d07c3fd024794563751b))
* opaque图层禁止修改相对矩阵 ([fb634b1](https://github.com/mastergo-design/plugin-typings/commit/fb634b1eb77d7df2f5d1eeb98bd53888586b0daa))


### Features

* 添加轮廓蒙层和是否可视属性，文本支持省略 ([89414ad](https://github.com/mastergo-design/plugin-typings/commit/89414ad67f398dd44055172b1d0f9ff47693b1d6))
* 增加pluginId ([321db49](https://github.com/mastergo-design/plugin-typings/commit/321db497ff6da8f2802bab2f5ea1c5e3f3a1fc76))
* document增加id ([d2bfdff](https://github.com/mastergo-design/plugin-typings/commit/d2bfdff8451eea4c09a757b6d01fec0c37f73e6f))



# [1.19.0](https://github.com/mastergo-design/plugin-typings/compare/v1.18.0...v1.19.0) (2023-04-11)


### Features

* 添加currentUser接口 ([ebc74c3](https://github.com/mastergo-design/plugin-typings/commit/ebc74c3f98f97cd0fb58867ceb05fb27767bc596))



# [1.18.0](https://github.com/mastergo-design/plugin-typings/compare/v1.17.1...v1.18.0) (2023-04-06)


### Features

* 容器图层增加expanded属性, 实例增加resetoverrides方法 ([a2d1bad](https://github.com/mastergo-design/plugin-typings/commit/a2d1bad715c5e6d3096c4c406ce73a1fc4f3b391))



## [1.17.1](https://github.com/mastergo-design/plugin-typings/compare/v1.17.0...v1.17.1) (2023-03-30)


### Bug Fixes

* getSharedPluginDataKeys返回错误 ([cb9c3cd](https://github.com/mastergo-design/plugin-typings/commit/cb9c3cd15fede7584fe1b253b91fbc67bd1ed993))



# [1.17.0](https://github.com/mastergo-design/plugin-typings/compare/v1.16.1...v1.17.0) (2023-03-30)


### Bug Fixes

* 完善flatten返回值类型 ([687ff5d](https://github.com/mastergo-design/plugin-typings/commit/687ff5de547be6f6ccc6d2f9b5c50dcbb1c014c0))
* 修复布尔组的childrenMixin的错误 ([25c6588](https://github.com/mastergo-design/plugin-typings/commit/25c6588c0a774733770a4eced4887a6f55024832))
* 修复instance的swapComponent和detachInstance类型错误 ([c8aa208](https://github.com/mastergo-design/plugin-typings/commit/c8aa208700fc4f5323bffc41737199360ee13f6b))
* userenderBounds注释错误 ([caae3fb](https://github.com/mastergo-design/plugin-typings/commit/caae3fbd654bfc970cedabc62bc1b548a78419f5))


### Features

* 实例切换首选项和公开嵌套实例 ([a821c55](https://github.com/mastergo-design/plugin-typings/commit/a821c55e7388286f9673da006659e51ea052883d))
* 移除group和布尔组的约束属性 ([a636dd4](https://github.com/mastergo-design/plugin-typings/commit/a636dd4d7fc2bb9ba1dff8550e5acef9401c4605))

## [1.16.2](https://github.com/mastergo-design/plugin-typings/compare/v1.16.1...v1.16.2) (2023-03-23)
### Bug Fixes

* 修复instance的swapComponent和detachInstance类型错误 ([c8aa208](https://github.com/mastergo-design/plugin-typings/commit/c8aa208700fc4f5323bffc41737199360ee13f6b))

## [1.16.1](https://github.com/mastergo-design/plugin-typings/compare/v1.16.0...v1.16.1) (2023-03-22)


### Bug Fixes

* groupNode和booleanOperation移除frameContainerMixin ([de52f6c](https://github.com/mastergo-design/plugin-typings/commit/de52f6cbb991c812de6fe7579293b16e336bde20))



# [1.16.0](https://github.com/mastergo-design/plugin-typings/compare/v1.15.1...v1.16.0) (2023-03-21)


### Features

* 修改combineAsVariants类型 ([16c2cd0](https://github.com/mastergo-design/plugin-typings/commit/16c2cd0c18e1c570fb4ebe70385c287e61865119))
* 修改combineAsVariantstype ([bd59082](https://github.com/mastergo-design/plugin-typings/commit/bd590829eda21bbeef0bbc01b57b9f3a2a1dc296))
* combineAsVariants ([f683658](https://github.com/mastergo-design/plugin-typings/commit/f683658e452024849a4e190b3782fe45d78f7de1))



## [1.15.1](https://github.com/mastergo-design/plugin-typings/compare/v1.15.0...v1.15.1) (2023-03-16)


### Bug Fixes

* 修复penNetwork错误类型 ([ea28765](https://github.com/mastergo-design/plugin-typings/commit/ea2876522eb76661e0cee898e97acee732081041))



# [1.15.0](https://github.com/mastergo-design/plugin-typings/compare/v1.14.0...v1.15.0) (2023-03-15)


### Features

* 添加notify方法参数, 以及关闭方法 ([ae12bba](https://github.com/mastergo-design/plugin-typings/commit/ae12bbafb0a00dc042911859b18fbdb2934ddbf4))
* SceneNodeMixin增加attachedConnectors ([62af223](https://github.com/mastergo-design/plugin-typings/commit/62af223ca0d88d16976c29a7516e7cb0244015ce))



# [1.14.0](https://github.com/mastergo-design/plugin-typings/compare/v1.13.0...v1.14.0) (2023-02-07)


### Features

* 增加异步导出接口exportAsync ([5327398](https://github.com/mastergo-design/plugin-typings/commit/532739851e5e0cc82ac0acbdc7195f7a780b354e))



# [1.13.0](https://github.com/mastergo-design/plugin-typings/compare/v1.12.0...v1.13.0) (2023-01-12)


### Bug Fixes

* 修复组件图层clone方法返回值类型错误问题 ([3558202](https://github.com/mastergo-design/plugin-typings/commit/35582022c3f5d201559efbbeb1e452d5838eef15))
* 修改错误componentPropertyReferences类型 ([dcdb0b8](https://github.com/mastergo-design/plugin-typings/commit/dcdb0b8a1fc22785c8bbf9add75b1a7b46215178))


### Features

* 补充组件属性类型 ([a58b2da](https://github.com/mastergo-design/plugin-typings/commit/a58b2da55d45c202ab4a593aa0aeb6d7e7feb844))
* 导出设置增加useRenderBounds, 增加不同类型区分导出数据 ([852044d](https://github.com/mastergo-design/plugin-typings/commit/852044dfd9047cec5f9e2414b0bf2455728b439f))
* 更改componentPropertyReferences类型 ([3e67ca1](https://github.com/mastergo-design/plugin-typings/commit/3e67ca1214cfee6838ab7188d40729d1154dbc46))
* 更换子组件props命名 ([76a1b75](https://github.com/mastergo-design/plugin-typings/commit/76a1b75469cb769fe86638f7d412442f23423849))
* 合并webp为image ([e4d1c13](https://github.com/mastergo-design/plugin-typings/commit/e4d1c133c566a2481799802cfb6991481e639cfa))
* 合并webp为image ([627bfa0](https://github.com/mastergo-design/plugin-typings/commit/627bfa04da410b661936c115b210a6431528cd77))
* 添加absoluteRenderBounds和absoluteBoundingBox接口 ([924b83a](https://github.com/mastergo-design/plugin-typings/commit/924b83a0d84896c05046bc83386570c039e502cc))
* 文字样式增加fontName ([8d72a18](https://github.com/mastergo-design/plugin-typings/commit/8d72a1849ef6666622a6efb403f4648ccaaa8c2a))
* 新增组件属性相关types ([a7f4e67](https://github.com/mastergo-design/plugin-typings/commit/a7f4e676f04f504d172402d74ccc8d5111867142))
* 修改absoluteRenderBounds和absoluteBoundingBox返回类型 ([b90dd96](https://github.com/mastergo-design/plugin-typings/commit/b90dd96c99e392ba9bbdb54260c13573dd02ba28))
* absoluteBoundingBox去除null返回值 ([7e903ef](https://github.com/mastergo-design/plugin-typings/commit/7e903ef72d059d0822ac6f1a6ad035e84392327d))



# [1.12.0](https://github.com/mastergo-design/plugin-typings/compare/v1.11.0...v1.12.0) (2022-12-20)


### Features

* 类型优化，添加ui.viewport和ui.moveTo ([8fc66ea](https://github.com/mastergo-design/plugin-typings/commit/8fc66eaa0da1992256b90cc8ce9ad93f5fe53766))
* 修改ui可视属性字段名 ([6cd233d](https://github.com/mastergo-design/plugin-typings/commit/6cd233dc6fb3e8b310bfd4cfb3bdfee5a0c1142c))



# [1.11.0](https://github.com/mastergo-design/plugin-typings/compare/v1.10.2...v1.11.0) (2022-12-15)


### Bug Fixes

* 修复错误的parent类型 ([b92257d](https://github.com/mastergo-design/plugin-typings/commit/b92257db0b34b8689328a82f523183161cef71c2))


### Features

* 添加getNodeByPosition接口 ([9cda766](https://github.com/mastergo-design/plugin-typings/commit/9cda7668c19e07f2f4755c81464efa11a25a5ab9))
* 文字分段样式增加lineHeightByPx描述实际px行高字段 ([0cd8111](https://github.com/mastergo-design/plugin-typings/commit/0cd81114b45304f0363f6f05a4a0a84ea8a9208f))
* 修改返回值类型 ([eb71a36](https://github.com/mastergo-design/plugin-typings/commit/eb71a36444ff1c2f714d686ac7476579a4fe0a23))



## [1.10.2](https://github.com/mastergo-design/plugin-typings/compare/v1.10.0...v1.10.2) (2022-12-13)


### Features

* 添加mg.mixed ([8196894](https://github.com/mastergo-design/plugin-typings/commit/8196894b5ad35214319dc311a52e1c441e36bc35))
* 废弃teamLibrary, 换成getTeamLibraryAsync([ffecaa](https://github.com/mastergo-design/plugin-typings/commit/ffecaaf8fae47530e75b818a7918716b4170a984))


# [1.10.0](https://github.com/mastergo-design/plugin-typings/compare/v1.9.0...v1.10.0) (2022-12-01)


### Features

* 文字分段样式增加fontWeight字重字段 ([3619b51](https://github.com/mastergo-design/plugin-typings/commit/3619b518fcd8cbd137df5fa0387bc8162fb53940))
* 文字新增百分比行高 ([a560491](https://github.com/mastergo-design/plugin-typings/commit/a560491b9fb146184fdce13d48b6eb58be4b6949))



# [1.9.0](https://github.com/mastergo-design/plugin-typings/compare/v1.8.0...v1.9.0) (2022-11-24)


### Bug Fixes

* 修复ComponentPropertyDefinitions类型不清晰的问题 ([dd8ad00](https://github.com/mastergo-design/plugin-typings/commit/dd8ad0049e2edfe48c18118991f15f0f97b90f87))
* 修复variantProperties类型不清晰问题 ([1da5b1d](https://github.com/mastergo-design/plugin-typings/commit/1da5b1dc57f3ad8b2116523e03e62165084d0453))
* 移除BooleanOperationNode, ComponentSetNode, InstanceNode无效的appendChild, insertChild方法 ([c3da0cd](https://github.com/mastergo-design/plugin-typings/commit/c3da0cdc00eb37728f816a05dbcd81fb4dd256b6))


### Features

* 添加flatten和rescale接口 ([dc87721](https://github.com/mastergo-design/plugin-typings/commit/dc87721478c725285e3e903beab045c6f175360c))
* 图层新增翻转接口/新增findAllWithCriteria接口/全局创建组件和创建容器方法新增可选参数 ([a318458](https://github.com/mastergo-design/plugin-typings/commit/a318458714cadf0e1c16613c73b3d77f866a3b70))
* 新增setRangeTextStyleId设置分段文字样式 ([7cd5e9c](https://github.com/mastergo-design/plugin-typings/commit/7cd5e9c59cc54a63f2c0a22cf992dcce5b2184ea))
* 与group等接口统一类型 ([4107784](https://github.com/mastergo-design/plugin-typings/commit/410778431defb243d3cc3a191d5fb9790f5ea26e))
* textNode增加setRangeFillStyleId ([f03314b](https://github.com/mastergo-design/plugin-typings/commit/f03314b1e32eb9c327b31ac487dbcb3148781da4))



# [1.8.0](https://github.com/mastergo-design/plugin-typings/compare/v1.7.1...v1.8.0) (2022-11-18)


### Features

* 添加clientStorage的deleteAsync和keysAsync方法 ([481d020](https://github.com/mastergo-design/plugin-typings/commit/481d020c0d7816ebab85290b5b36437474f30761))



## [1.7.1](https://github.com/mastergo-design/plugin-typings/compare/v1.7.0...v1.7.1) (2022-11-16)



# [1.7.0](https://github.com/mastergo-design/plugin-typings/compare/v1.6.1...v1.7.0) (2022-11-11)


### Bug Fixes

* 删除PageNode不存在的pluginData相关接口 ([6bf26d0](https://github.com/mastergo-design/plugin-typings/commit/6bf26d0957859516e02b3a49b4ebae42fe2810f8))
* 修复Document findAll和findOne入参出参类型错误问题 ([4576d99](https://github.com/mastergo-design/plugin-typings/commit/4576d998fa9f2c65cd37587ec3f2ef11e1c23654))
* 修复DocumentNode类型错误问题 ([b34511e](https://github.com/mastergo-design/plugin-typings/commit/b34511ed489d9e20b78b6bc25de9d14f126b5ea6))
* 修复export接口返回类型错误问题 ([8760817](https://github.com/mastergo-design/plugin-typings/commit/87608176944225bc69e27587772b42bbde2ca246))


### Features

* 添加ShowUIOptions.x, ShowUIOption.y ([298e252](https://github.com/mastergo-design/plugin-typings/commit/298e252bfc655245d6829d7598dd54f8d52e92dd))
* 新增teamLibrary, importComponentByKeyAsync, importComponentSetByKeyAsync, importStyleByKeyAsync等团队库接口 ([8a59a5c](https://github.com/mastergo-design/plugin-typings/commit/8a59a5cc5991fe6b2e0a7b4626d355fc90070135))



# 1.6.1 (2022-11-09)


### Features

* viewport增加rulerVisible控制标识显示和layoutGridVisible控制布局网格展示
  增加resizeToFit()让容器图层缩放到和内容尺寸一致
  增加文字列表样式listStyle ([2d22357](https://github.com/mastergo-design/plugin-typings/commit/2d22357015b51c5f80efc33c8dcfbd32d1504cf2))



# [1.5.0] (2022-10-18)


### Features

* 添加command、run 

# [1.4.0] (2022-10-13)


### Features

* 调整changelog 
* 连接线增加bound 
* 限定master 
* 修复loadFontAsync的返回类型错误问题 
* 移除test 
* 增加锁定比例字段 
* 增加自动布局相关定义 
* 增加ignore 


# [1.3.0] (2022-09-30)


### Features

* 连接线增加bound 
* 修复loadFontAsync的返回类型错误问题 
* 增加锁定比例字段 
* 增加自动布局相关定义 

# [1.1.0] (2022-09-16)


### Bug Fixes

* 限制连接线的strokeAlign为center 
* 修复connector的strokeAlign可写的bug 


### Features

* 添加textcase类型 
* 完善连接点类型 
* 移除超链接,等待接入新版 
* 移除createText参数 
* 增加connector类型typings 



# [1.0.0] (2022-09-02)


### Bug Fixes

* 修复strokeStyle type错误问题 


### Features

* 补充lineNode strokeCap 
* 补充scaleMode 
* 更新package设置及readme 
* 整理npm包,移除工具函数 



# [1.0.0] (2022-09-02)


### Bug Fixes

* 修复strokeStyle type错误问题 


### Features

* 补充lineNode strokeCap 
* 补充scaleMode 
* 更新package设置及readme 
* 整理npm包,移除工具函数 



# [1.0.0] (2022-09-02)


### Bug Fixes

* 修复strokeStyle type错误问题 


### Features

* 补充lineNode strokeCap 
* 补充scaleMode 
* 更新package设置及readme 
* 整理npm包,移除工具函数 



# [1.1.0] (2022-09-02)


### Bug Fixes

* 修复strokeStyle type错误问题 


### Features

* 补充lineNode strokeCap 
* 补充scaleMode 
* 更新package设置及readme 
* 整理npm包,移除工具函数 



# [0.4.0] (2022-07-22)


### Bug Fixes

* 修复booleanoperation的type错误 


### Features

* 添加单边描边类型 
* 增加获取自定义样式列表接口 
* 增加document name 属性 



## [0.3.1] (2022-07-08)



# [0.3.0] (2022-07-08)



# [0.3.0] (2022-07-08)



# [0.2.0] (2022-07-01)



# [0.27.0] (2022-01-25)


### Features

* new mg api 



## [0.26.1] (2021-12-23)



# [0.26.0] (2021-12-23)


### Features

* 添加颜色转换函数 



## [0.25.1] (2021-12-23)



# [0.25.0] (2021-12-22)


### Features

* 添加 paint 工具函数 



# [0.24.0] (2021-12-21)


### Features

* add useAbsoluteBounds for ExportSettings 



## [0.23.1] (2021-12-21)


### Features

* add visible option for ShowUIOptions 
* update 



# [0.23.0] (2021-12-21)


### Features

* add relativeTransform 



## [0.22.1] (2021-12-20)



# [0.22.0] (2021-11-30)


### Bug Fixes

* change showUI interface 



# [0.21.0] (2021-11-17)


### Features

* add text superlink interfacee 



# [0.20.0] (2021-11-17)


### Bug Fixes

* fix notify 



# [0.19.0] (2021-11-17)


### Bug Fixes

* fix notify interface 



# [0.18.0] (2021-11-17)


### Bug Fixes

* remove useless imagePaint properties 



# [0.17.0] (2021-11-17)


### Features

* add image interface and createImage 



# [0.16.0] (2021-11-09)


### Bug Fixes

* setRangeTextDecoration 



# [0.15.0] (2021-11-09)


### Bug Fixes

* setRangeLineHeight 



# [0.14.0] (2021-11-09)


### Bug Fixes

* lineheight 



# [0.13.0] (2021-11-09)


### Bug Fixes

* range letterspacing 



# [0.12.0] (2021-11-09)


### Bug Fixes

* text setRangeFont 


### Features

* add removed 



# [0.22.0] (2021-11-30)

### Bug Fixes

- change showUI interface 

# [0.21.0] (2021-11-17)

### Features

- add text superlink interfacee 

# [0.20.0] (2021-11-17)

### Bug Fixes

- fix notify 

# [0.19.0] (2021-11-17)

### Bug Fixes

- fix notify interface 

# [0.18.0] (2021-11-17)

### Bug Fixes

- remove useless imagePaint properties 

# [0.17.0] (2021-11-17)

### Features

- add image interface and createImage 

# [0.16.0] (2021-11-09)

### Bug Fixes

- setRangeTextDecoration 

# [0.15.0] (2021-11-09)

### Bug Fixes

- setRangeLineHeight 

# [0.14.0] (2021-11-09)

### Bug Fixes

- lineheight 

# [0.13.0] (2021-11-09)

### Bug Fixes

- range letterspacing 

# [0.12.0] (2021-11-09)

### Bug Fixes

- text setRangeFont 

# [0.11.0] (2021-11-04)

### Features

- add removed 

# [0.10.0] (2021-11-02)

## [0.9.1] (2021-10-28)

### Features

- 补充组件与实例相关接口 

# [0.9.0] (2021-10-28)

### Features

- 文本节点相关接口类型 

## [0.8.1] (2021-10-27)

### Features

- 字体加载 api 

# [0.8.0] (2021-10-27)

### Features

- 添加 clone() 类型 

## [0.7.1] (2021-10-26)

### Bug Fixes

- BlurEffect 增加 blendMode 

# [0.7.0] (2021-10-26)

### Features

- 补充样式相关的 api 

## [0.6.1] (2021-10-18)

### Features

- 支持 flexGrow 和 alignSelf 

# [0.6.0] (2021-10-11)

### Features

- support ui.notify() & mastergo.saveVersionHistoryAsync 

# [0.5.0] (2021-10-09)

### Features

- auto layout 

## [0.4.9] (2021-09-28)

### Bug Fixes

- some tweak 

## [0.4.8] (2021-09-26)

### Bug Fixes

- export typings 

## [0.4.7] (2021-09-24)

### Bug Fixes

- rename bound to bounds 

## [0.4.6] (2021-09-24)

### Bug Fixes

- the type of ui.onmessage 

## [0.4.5] (2021-09-24)

### Bug Fixes

- tweak the type of ui.postMessage 

## [0.4.4] (2021-09-23)

### Bug Fixes

- the off type 
- types 

## [0.4.3] (2021-09-23)

### Bug Fixes

- PageNode's children should be SceneNode 

## [0.4.2] (2021-09-23)

### Bug Fixes

- tweak typings 

## [0.4.1] (2021-09-22)

### Bug Fixes

- upgrade layout mixin 

# [0.4.0] (2021-09-22)

### Features

- support children methods 

# [0.3.0] (2021-09-17)

### Features

- support some methods 

# [0.2.0] (2021-09-17)

### Bug Fixes

- concat dts 

# 0.1.0 (2021-09-17)
