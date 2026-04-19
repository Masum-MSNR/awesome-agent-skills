# awesome-agent-skills

A hub of curated, production-ready agent skills for building mobile apps with AI coding agents.

Each collection in this hub is its own repository: a set of `SKILL.md` files, an `Agent.md` with project conventions, and dual licensing (MIT for code, CC BY 4.0 for docs).

## Collections

### By platform / stack

| Repository | Focus |
| --- | --- |
| [awesome-flutter-agent-skills](https://github.com/Masum-MSNR/awesome-flutter-agent-skills) | Flutter / Dart |
| [awesome-ios-agent-skills](https://github.com/Masum-MSNR/awesome-ios-agent-skills) | iOS / Swift / SwiftUI |
| [awesome-react-native-agent-skills](https://github.com/Masum-MSNR/awesome-react-native-agent-skills) | React Native / TypeScript |
| [awesome-kotlin-android-agent-skills](https://github.com/Masum-MSNR/awesome-kotlin-android-agent-skills) | Android / Kotlin / Compose |
| [awesome-java-android-agent-skills](https://github.com/Masum-MSNR/awesome-java-android-agent-skills) | Android / Java |
| [awesome-kotlin-multiplatform-agent-skills](https://github.com/Masum-MSNR/awesome-kotlin-multiplatform-agent-skills) | Kotlin Multiplatform / Compose Multiplatform |

### Cross-platform workflows

| Repository | Focus |
| --- | --- |
| [awesome-mobile-agent-skills](https://github.com/Masum-MSNR/awesome-mobile-agent-skills) | Stack-agnostic mobile skills |
| [awesome-mobile-testing-agent-skills](https://github.com/Masum-MSNR/awesome-mobile-testing-agent-skills) | Unit, widget, UI, E2E testing |
| [awesome-mobile-release-agent-skills](https://github.com/Masum-MSNR/awesome-mobile-release-agent-skills) | Signing, versioning, store submissions |
| [awesome-mobile-performance-agent-skills](https://github.com/Masum-MSNR/awesome-mobile-performance-agent-skills) | Startup, memory, frame-rate, network |
| [awesome-mobile-security-agent-skills](https://github.com/Masum-MSNR/awesome-mobile-security-agent-skills) | Storage, transport, auth, hardening |
| [awesome-mobile-accessibility-agent-skills](https://github.com/Masum-MSNR/awesome-mobile-accessibility-agent-skills) | A11y, screen readers, contrast, motion |
| [awesome-mobile-observability-agent-skills](https://github.com/Masum-MSNR/awesome-mobile-observability-agent-skills) | Logging, metrics, tracing, crash reporting |
| [awesome-mobile-backend-agent-skills](https://github.com/Masum-MSNR/awesome-mobile-backend-agent-skills) | APIs, auth, push, sync, BaaS |
| [awesome-mobile-design-system-agent-skills](https://github.com/Masum-MSNR/awesome-mobile-design-system-agent-skills) | Tokens, components, theming |

## How a collection is structured

```
repo/
├── README.md              Overview + skill index
├── Agent.md               Project-wide conventions the agent should follow
├── LICENSE                Dual-license explainer
├── LICENSE-CODE           MIT (code samples)
├── LICENSE-DOCS           CC BY 4.0 (prose, skill docs)
└── .github/skills/
    └── <category>/<skill>/SKILL.md
```

Each `SKILL.md` has YAML frontmatter, numbered instruction sections, real code samples, and a checklist.

## Using these skills with an agent

1. Clone or reference the collection your project needs.
2. Point your agent at the repo (or copy `.github/skills/...` into your own repo).
3. The agent reads `Agent.md` for project conventions and `SKILL.md` files for task-specific instructions.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The same guide is vendored into every collection so each repo is self-contained.

## License

- Code samples: [MIT](LICENSE-CODE)
- Documentation and skill prose: [CC BY 4.0](LICENSE-DOCS)
- See [LICENSE](LICENSE) for the mapping.
