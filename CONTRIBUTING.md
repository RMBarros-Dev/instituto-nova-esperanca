# Contribuição | Contributing

## Português

Projeto de estudo de uma plataforma institucional estática, multilíngue e PWA. Não trate conteúdo, parcerias ou indicadores como validados só por estarem no repositório.

Use [Issues](https://github.com/RMBarros-Dev/instituto-nova-esperanca/issues) para dúvidas técnicas, problemas comuns e sugestões. Para propor uma solução, abra um pull request pequeno e informe o objetivo, arquivos afetados, verificações e limitações conhecidas. Para segurança ou conduta, use os canais privados da [política de segurança](SECURITY.md) ou do [código de conduta](CODE_OF_CONDUCT.md).

Use Node.js 22. Execute `npm run dev` na raiz e abra o endereço anunciado no terminal. O `package.json` atual não declara dependências e não há lockfile versionado; os comandos de QA e build são os mesmos do CI.

Da raiz do repositório, execute:

```sh
npm run qa
npm run test:i18n
npm run build
```

Confira os seis idiomas (português, inglês, espanhol, francês, alemão e japonês), navegação por teclado, contraste, texto alternativo e movimento reduzido quando aplicável. Revise com Git os arquivos gerados pelo build. Não inclua dados pessoais ou credenciais, nem publique alegações institucionais, parcerias ou materiais sem fonte e autorização.

O campo `license` de `package.json` declara MIT, mas não há arquivo de licença identificado na raiz; este guia não altera os direitos sobre o código ou materiais. Verifique a autorização do titular para reutilizar ou incorporar material de terceiros.

## English

A study project for a static multilingual institutional website and PWA. Repository content is not evidence that institutional claims or partnerships are verified.

Use [Issues](https://github.com/RMBarros-Dev/instituto-nova-esperanca/issues) for technical questions, ordinary bugs and suggestions. Use a focused pull request to describe intent, affected files, checks and known limitations. Report security or conduct concerns privately through the [security policy](SECURITY.md) or [code of conduct](CODE_OF_CONDUCT.md).

Use Node.js 22. Run `npm run dev` at the repository root and open the address printed in the terminal. The current package manifest declares no dependencies and there is no tracked lockfile; QA and build use the same commands as CI.

From the repository root:

```sh
npm run qa
npm run test:i18n
npm run build
```

Check the six locales (Portuguese, English, Spanish, French, German and Japanese), keyboard navigation, contrast, alternative text and reduced-motion preferences when relevant. Review generated assets in Git after the build. Do not include credentials, personal data, or unauthorized and unverified institutional claims, partnerships or materials.

The `license` field in `package.json` declares MIT, but no license file was identified in the root. This guide does not change rights in the code or materials. Verify the rights holder's permission before reusing or adding third-party material.
