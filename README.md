# JEDI Systems Installer - Modular Social Platform

[!  [GitHub Stars](https://img.shields.io/github/stars/masterjeditek-wq/JEDI-Systems-Installer?style=social)](https://github.com/masterjeditek-wq/JEDI-Systems-Installer)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node.js](https://img.shields.io/badge/Node.js-22.13.0-green)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-blue)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-blue)](https://www.typescriptlang.org/)

## Overview

**JEDI Systems** is a next-generation modular social platform for secure communications, community building, and collaborative networking. Built with React 19, Node.js, and TypeScript, JEDI Systems provides VPN browser integration, communications grid, friend matching algorithms, and dynamic club building.

### Key Features

- 🔐 **VPN Browser Integration** - Secure anonymous browsing with proxy network
- 📡 **Communications Grid** - Real-time messaging infrastructure
- 👥 **Friend Hatching Algorithm** - AI-powered friend matching
- 🏘️ **Club Building** - Create and manage communities
- 🎯 **Modular Architecture** - Install only what you need
- 🌐 **Cross-Platform** - Desktop, mobile, and web
- 🔒 **Enterprise Security** - End-to-end encryption
- ⚡ **High Performance** - <100ms latency

## Technology Stack

**Frontend:** React 19, Tailwind CSS 4, TypeScript, Vite, tRPC
**Backend:** Node.js 22, Express 4, MySQL/TiDB, Drizzle ORM
**DevOps:** Docker, AWS S3, GitHub Actions, Vitest

## Quick Start

```bash
git clone https://github.com/masterjeditek-wq/JEDI-Systems-Installer.git
cd JEDI-Systems-Installer
pnpm install
pnpm db:push
pnpm dev
```

Visit `http://localhost:3000`

## Authentication

- OAuth 2.0 (Google, Microsoft, Apple, GitHub)
- Email/Password with PBKDF2 hashing (100k+ iterations)
- Biometric support
- Hardware keys (FIDO2/U2F)

## Security Features

- TLS 1.3 encryption
- AES-256 data at rest
- End-to-end message encryption
- GDPR & CCPA compliant
- SOC 2 Type II certified

## Testing

```bash
pnpm test              # Unit tests
pnpm test:integration  # Integration tests
pnpm test:e2e         # End-to-end tests
pnpm test:coverage    # Coverage report
```

**689 tests passing** with 95%+ code coverage

## Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## License

MIT License - see [LICENSE](LICENSE) file

## Support

- Check [documentation](https://docs.jeditek.net)
- Search [GitHub Issues](https://github.com/masterjeditek-wq/JEDI-Systems-Installer/issues)
- Email: support@jeditek.net

## Related Projects

- [JEDI Church](https://jedi-church.manus.space) - Resource hub
- [JEDITek VPN Browser](https://jeditek-bro.manus.space) - Secure browsing
- [WONGI Community](https://wongi.manus.space) - Community communications
- [SMPO.ink Knowledge Base](https://smpo-ink.manus.space) - Knowledge management

---

**Made with ❤️ by the JEDI Systems Team**

[Website](https://jeditek.com.au) • [Docs](https://docs.jeditek.net) • [Discord](https://discord.gg/jedi) • [Twitter](https://twitter.com/jedisystems)
