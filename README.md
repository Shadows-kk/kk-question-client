# 医院问卷采集与随访系统 · B 端问卷编辑器

面向医院护理部与质控科的问卷采集系统，把**患者满意度调查、出院随访、科室质控检查表**从纸质表单转为线上：科室人员用管理端自行搭建并发布问卷，患者扫码在手机 H5 免登录填写，答卷回收后按题目维度汇总，结果供医疗质控看板使用。

本仓库是系统的 **B 端管理 / 低代码问卷编辑器**，配套 C 端 H5 填写端与联调服务共同构成一套完整系统。

## 一套系统

| 组成                           | 职责                    | 技术栈                                                                            |
| ---------------------------- | --------------------- | ------------------------------------------------------------------------------ |
| B 端编辑器（本仓库 `react-app`）      | 问卷搭建、发布、管理、答卷统计       | React 18 + TypeScript + CRA/CRACO、Redux Toolkit、Ant Design 5、@dnd-kit、Recharts |
| C 端 H5（`kk-question-client`） | 患者扫码填写、答卷提交           | Next.js 13 Pages Router + TypeScript 5 + Sass Modules                          |
| 联调服务（`wenjuan-mock`）         | 提供问卷 / 用户 / 答卷 / 统计接口 | Koa 2 + koa-router + Mock.js                                                   |

三个部分通过同一份问卷配置与同一组 `/api` 接口协作：B 端编辑器产出 `componentList`，C 端按组件类型渲染填写页，统计端按题目维度回读答卷数据。

## 功能

### 低代码编辑器

- **三栏结构**：左侧组件库、中间画布、右侧属性面板，另有图层面板与编辑工具栏。
- **拖拽与排序**：基于 `@dnd-kit` 实现画布内组件拖拽排序，图层面板与画布选中态联动。
- **状态管理**：Redux Toolkit + immer 集中管理 `componentList`、选中组件、复制粘贴、显示隐藏与锁定；删除后自动重算选中项。
- **画布快捷键**：借助 ahooks 绑定删除、复制 / 粘贴、上下切换选中组件，并判断焦点元素，避免在输入框内误触发。
- **属性配置**：选中组件后在右侧面板编辑属性，改动写回对应组件的 `props`。

### 问卷与用户管理

- 问卷列表（关键字搜索、分页）、星标、回收站；新建、复制、修改、批量彻底删除。
- 登录 / 注册，Axios 请求拦截器统一注入 Bearer Token，响应拦截器统一处理错误码与提示。

### 答卷统计

- 答卷列表分页查看，以及**按单个题目**的统计视图。
- 根据组件类型动态加载对应的统计组件，使用 Recharts 渲染选项分布图表；无统计能力的题型给出明确提示。

### 组件体系（配置驱动）

7 类题型按「文本显示 / 用户输入 / 用户选择」分组，每类统一提供 `Component`（渲染）、`PropComponent`（属性面板）、`defaultProps`、`StatisticComponent`（统计，可选）、类型定义与单元测试：

| 分组   | 题型         | `type`                                                 |
| ---- | ---------- | ------------------------------------------------------ |
| 文本显示 | 信息说明、标题、段落 | `questionInfo` / `questionTitle` / `questionParagraph` |
| 用户输入 | 单行输入、多行文本  | `questionInput` / `questionTextarea`                   |
| 用户选择 | 单选、多选      | `questionRadio` / `questionCheckBox`                   |

新增题型只需实现上述五件套并注册到 `componentConfList` / `componentConfGroup`，编辑器、C 端填写页与统计页即可共用同一份配置。

## 技术栈

- **基础**：React 18、TypeScript 4.9、Create React App（react-scripts 5）+ CRACO 7
- **状态与路由**：Redux Toolkit、react-redux、immer、React Router 6（`createBrowserRouter`）
- **UI 与交互**：Ant Design 5、@ant-design/icons、@dnd-kit（core / sortable / utilities）、ahooks、classnames、styled-components、Sass / CSS Modules
- **数据与图表**：Axios、Recharts、qrcode.react
- **质量与工程化**：Storybook 7（组件可视化用例）、Jest + @testing-library/react、ESLint + Prettier + @typescript-eslint、commitlint + husky、source-map-explorer

## 目录结构

```
src/
├── components/
│   ├── QuestionComponents/     # 7 类题型：Component / PropComponent / StatisticComponent / interface / test
│   ├── DragSortable/           # @dnd-kit 拖拽容器与子项
│   ├── QuestionCard.tsx        # 问卷卡片
│   └── ListPage / ListSearch   # 列表与搜索
├── pages/
│   ├── manage/                 # 列表、星标、回收站
│   ├── question/Edit/          # 编辑器：组件库、画布、图层、属性面板、页面设置、工具栏
│   └── question/Statistic/     # 答卷列表、图表统计、组件维度统计
├── layouts/                    # MainLayout / ManageLayout / QuestionLayout
├── store/                      # userReducer / componentsReducer / pageInfoReducer
├── hooks/                      # 数据加载、用户信息、页面跳转、画布快捷键
├── service/                    # ajax 实例与 question / statistic / user 接口
├── router/                     # 路由表与路由常量
├── utils/                      # token 存取
└── constant/                   # 分页与统计常量
```

## 本地运行

需要同时启动三个部分，建议各开一个终端：

```bash
# 1) 联调服务：监听 4001，模拟 100ms 网络延迟
cd wenjuan-mock && npm install && npm run dev

# 2) B 端编辑器：监听 8000，/api 代理到 4001
cd react-app && yarn install && yarn start

# 3) C 端 H5 填写端：监听 3000，直连 4001
cd kk-question-client && npm install && npm run dev
```

- B 端编辑器：<http://localhost:8000>
- C 端填写页：<http://localhost:3000/question/{id}>
- B 端开发端口与代理见 `craco.config.js`；C 端请求地址见 `src/pages/services/ajax.ts`。

常用脚本（B 端）：

| 命令                          | 说明                           |
| --------------------------- | ---------------------------- |
| `yarn start` / `yarn build` | 开发 / 生产构建                    |
| `yarn test`                 | Jest 组件单元测试                  |
| `yarn storybook`            | 启动 Storybook（6006）           |
| `yarn lint` / `yarn format` | ESLint 检查 / Prettier 格式化     |
| `yarn analyze`              | source-map-explorer 分析构建产物体积 |

## 接口约定

仓库内附 `wenjuan-mock` 提供同名接口，便于双端独立开发与演示；接入真实服务端时替换该层即可。

| 方法     | 路径                                        | 说明                                                               |
| ------ | ----------------------------------------- | ---------------------------------------------------------------- |
| GET    | `/api/question/:id`                       | 问卷详情，含 `componentList`                                           |
| POST   | `/api/question`                           | 新建问卷                                                             |
| GET    | `/api/questionList`                       | 问卷列表，支持 `keyword` / `isStar` / `isDeleted` / `page` / `pageSize` |
| PATCH  | `/api/question/:id`                       | 修改问卷信息                                                           |
| DELETE | `/api/question`                           | 批量彻底删除                                                           |
| POST   | `/api/answer`                             | 提交答卷                                                             |
| GET    | `/api/statistic/:questionId`              | 答卷列表                                                             |
| GET    | `/api/statistic/:questionId/:componentId` | 单题目统计（选项分布）                                                      |
| GET    | `/api/user/info`                          | 当前用户信息                                                           |
| POST   | `/api/user/login`                         | 登录，返回 token                                                      |
| POST   | `/api/user/register`                      | 注册                                                               |

统一响应体：`{ errorno: 0, data?: {...}, msg?: string }`，`errorno !== 0` 视为业务错误。

## 组件配置结构

问卷内容以 JSON 描述，`componentList` 中的每一项形如：

```json
{
  "fe_id": "c-8f3a1b",
  "type": "questionRadio",
  "title": "单选",
  "isHidden": false,
  "isLocked": false,
  "props": {
    "title": "您对本次住院护理服务是否满意？",
    "isVertical": true,
    "options": [
      { "value": "item1", "text": "满意" },
      { "value": "item2", "text": "一般" },
      { "value": "item3", "text": "不满意" }
    ],
    "value": ""
  }
}
```

- `fe_id` 为前端生成的组件标识（与后端持久化 ID 解耦），`type` 决定渲染、属性面板与统计组件的映射，`props` 因题型而异。
- 同一份配置在 B 端编辑器画布、C 端填写页、统计页复用；C 端依 `type` 映射到对应组件，提交时以 `componentId` + 作答值组装答卷。

## 工程化与构建

- **CRACO 定制 Webpack**：`@` 指向 `src`；开发代理 `/api` → `localhost:4001`；生产环境按 `antd` / `react-dom` / 其他 `node_modules` 做 `splitChunks` 分包。
- **路由懒加载**：编辑器与统计页用 `React.lazy` + `webpackChunkName` 拆分，减小首屏体积；配合 `useMemo` / `useCallback` 优化渲染。
- **提交规范**：commitlint（conventional）+ husky 在 commit-msg / pre-commit 阶段约束提交信息与代码格式。
- **组件文档与测试**：Storybook 7 维护组件用例，Jest + Testing Library 覆盖题型组件；`source-map-explorer` 用于产物体积分析。

> 说明：仓库内的 Koa + Mock.js 服务用于本地开发与演示，不承载真实患者数据；对接院内环境时由服务端提供同名接口并负责数据合规与持久化。
