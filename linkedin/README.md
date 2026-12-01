# LinkedIn

Esta pasta reúne os materiais prontos para atualizar o perfil público.

- Headline: `./headline.md`
- Sobre em português: `./about.pt.md`
- Sobre em inglês: `./about.en.md`
- Capa HTML: `./cover.html`
- Capa PNG pronta: `./assets/linkedin-cover.png`
- Drafts de posts: `./drafts/`

A headline principal é a mesma do LinkedIn atualizado em dezembro de 2026. O sobre em português foi reescrito a partir desse perfil, e o inglês é a tradução dele. Se houver diferença, vale o texto do LinkedIn.

## Capa

A capa foi desenhada em HTML/CSS no tamanho base recomendado pelo LinkedIn: `1584x396`.

O PNG versionado para upload direto fica em `./assets/linkedin-cover.png` e está em 2x (`3168x792`) para melhor nitidez mantendo a mesma proporção.

### Gerar PNG pelo navegador

1. Abra `linkedin/cover.html` no navegador.
2. Use DevTools para simular uma viewport de `1584x396`.
3. Exporte ou tire screenshot em PNG.

### Gerar PNG via linha de comando

```bash
google-chrome --headless=new --disable-gpu --window-size=1584,396 --force-device-scale-factor=2 --screenshot=linkedin-cover.png linkedin/cover.html
```

## Direção de conteúdo

O posicionamento atual é:

- Desenvolvedor Full Stack.
- TypeScript, Next.js, React e Node.js, com PostgreSQL, testes automatizados e CI/CD no Azure DevOps.
- Trabalho atual em um SaaS de saúde web e mobile, do requisito à publicação, com privacidade e LGPD no dia a dia.
- Ponte entre produto e engenharia: SRS, user stories, critérios de aceitação e backlog.
- IA como ferramenta, sempre com processo: entender, revisar, testar e validar antes de integrar.
- Fundador da Kosmel Studios, estúdio indie de jogos formado por duas pessoas; o ROLL CALL é apresentado pela premissa e pelo processo do estúdio, e o código é privado.
- Experiência atual na Control Led descrita em alto nível, sem nome de produto, clientes ou detalhes internos.
