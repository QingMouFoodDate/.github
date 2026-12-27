# .github

> 维护 [QingMouFoodDate](https://github.com/QingMouFoodDate) 组织的公开主页展示与跨仓可复用 CI 门禁配置。

---

## 一、目录结构与职责

```text
.github/
├── README.md                     # 组织级配置仓库说明
├── .gitignore                    # Git 忽略规则
├── .gitattributes                # 跨平台纯 LF 换行约束
├── .pre-commit-config.yaml       # 提交前自动化门禁配置
├── .github/
│   ├── PULL_REQUEST_TEMPLATE.md  # 组织级合并请求与门禁自查模板
│   └── workflows/
│       ├── ci.yml                # 组织工作流 YAML 语法与结构校验
│       └── reusable-contract-check.yml # 跨仓可复用契约与质量门禁工作流
└── profile/
    └── README.md                 # 组织公开主页源文件，由 GitHub 渲染于组织首页
```

- **主页源码**：[`profile/README.md`](profile/README.md)
- **线上主页**：[github.com/QingMouFoodDate](https://github.com/QingMouFoodDate)
- **八仓协同范围**：服务于 `.github`、`ProjectPRD`、`InferPlatform`、`ModelTrain`、`data`、`WebClient`、`WxClient`、`MobileClient` 八仓体系；工作区边界与门禁规程以 `ProjectPRD/standards/工作区规范.md` 为单一事实源，研发里程碑与阶段进展见 `ProjectPRD/开发路线.md`。
- **工作流清单**：[ci.yml](.github/workflows/ci.yml)（组织级 YAML 语法与卫生检查）与 [reusable-contract-check.yml](.github/workflows/reusable-contract-check.yml)（使用轻量依赖清单 `ProjectPRD/standards/requirements-contracts.txt` 统一调用 `contracts.py` 进行跨语言契约校验与离线 Schema 核验）。

---

## 二、维护准则

1. **内容收敛**：对外公开展示内容统一在 [`profile/README.md`](profile/README.md) 中维护，遵守知识产权“先申请、后公开”保密原则；
2. **隐私脱敏**：不得提交本地私有路径、服务器密钥凭证或未脱敏样本；
3. **状态求真**：主页所列工程状态须与实际研发进展保持同步，不得将规划目标写为已验收成果；
4. **自动生效**：变更经审查合入 `main` 分支后，GitHub 组织首页自动更新。
