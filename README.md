# QA Clicker

Um jogo incremental de gerenciamento inspirado na rotina de uma equipe de **Quality Assurance (QA)**.

Comece com uma pequena bancada de homologação, valide tickets, acumule pontos de qualidade, contrate analistas, automatize testes e publique releases. O objetivo é transformar uma operação de QA em uma verdadeira referência em qualidade de software — sem deixar os bugs escaparem para produção.

## Como jogar

1. Valide tickets clicando em **Validar ticket**, no laboratório ou utilizando a tecla **Espaço**.
2. Utilize os pontos acumulados para contratar integrantes da equipe, adquirir ferramentas e investir em infraestrutura.
3. Aumente a produção automática para continuar evoluindo enquanto estiver ausente.
4. Publique releases ao atingir as metas para receber bônus de produção.
5. Desbloqueie conquistas e experimente diferentes estratégias de progressão.

Os cenários são inspirados em situações do cotidiano de QA, como regressões, PRs sem evidências, erros fiscais, NF-e, RTC, DIFAL, PDV, APIs e problemas em ambientes de homologação.

## Executando localmente

O projeto utiliza tecnologias web nativas e não possui dependências obrigatórias, backend ou etapa de compilação.

### Opção 1 — Abrir no navegador

Abra o arquivo [dist/index.html](dist/index.html) diretamente no navegador. Mantenha o arquivo `game.js` na mesma pasta.

### Opção 2 — Servidor local

Caso tenha Python 3 instalado, execute na raiz do repositório:

```bash
python -m http.server 8000 --directory dist
```

Acesse [http://localhost:8000](http://localhost:8000) no navegador.

## Tecnologias

- **HTML5** — estrutura e interface do jogo.
- **CSS3** — identidade visual, animações e responsividade.
- **JavaScript (Vanilla)** — mecânicas, economia, progressão e estado.
- **Canvas 2D** — representação visual do escritório.
- **LocalStorage** — persistência local do progresso.

## Estrutura atual

```text
qa-clicker/
├── dist/
│   ├── index.html    # Interface e estilos
│   └── game.js       # Lógica e mecânicas
└── README.md
```

O jogo pode ser hospedado como um site estático, servindo a pasta `dist/`.

## Evolução do projeto

O QA Clicker é desenvolvido em entregas incrementais, com versões dedicadas a funcionalidades, balanceamento e melhorias de qualidade.

| Versão | Evolução |
| --- | --- |
| V2 | Expansão da loja, conquistas e identidade visual |
| V3 / V3.1 | Rebalanceamento da economia e desbloqueio progressivo |
| V4 / V4.1 | Sistema de missões e eventos aleatórios |
| V5 / V5.1 | Escritório expansível e aprimoramento da pixel art |
| V5.2 | Galeria de troféus, raridades e conquistas secretas |
| V6 | Prestígio e árvore de especializações |
| V6.1 | Estatísticas, melhorias na loja, acessibilidade e backup |

**Estado do repositório:** o código presente em `dist/` corresponde à V2. A V6.1 foi disponibilizada separadamente como HTML independente; a integração da versão mais recente ao repositório e a modularização do código são próximos passos.

## Salvamentos

O progresso é armazenado localmente no navegador. A interface permite exportar e importar backups.

Antes de trocar de versão, limpar os dados do navegador ou mudar de ambiente de hospedagem, exporte o progresso. A compatibilidade entre versões depende das regras de migração de cada lançamento.

## Contribuindo

Contribuições são bem-vindas! Novas mecânicas, sugestões de balanceamento, artes, correções e melhorias de acessibilidade podem ser discutidas antes da implementação.

Fluxo de desenvolvimento recomendado:

1. Abra uma issue descrevendo a proposta ou o problema.
2. Crie uma branch a partir da `main`.
3. Implemente a alteração mantendo o escopo da entrega.
4. Execute os testes relevantes e registre evidências.
5. Abra um Pull Request com contexto, alterações e cenários validados.

Sugestão de branches:

- `feat/nova-funcionalidade`
- `fix/correcao-de-bug`
- `refactor/modularizacao`
- `docs/atualizacao-readme`

### Checklist de QA para Pull Requests

- [ ] A funcionalidade atende ao objetivo proposto.
- [ ] As mecânicas existentes continuam funcionando.
- [ ] O balanceamento econômico foi preservado ou a mudança foi documentada.
- [ ] O salvamento e a restauração foram verificados quando aplicável.
- [ ] A interface permanece responsiva e legível.
- [ ] Foram anexadas evidências dos testes realizados.
- [ ] O changelog foi atualizado quando necessário.

## Roadmap

- [x] Integrar a V6.1 ao repositório.
- [ ] Modularizar o código por sistemas do jogo.
- [ ] Incorporar testes automatizados de regressão e simulações econômicas.
- [ ] Melhorar a introdução e a orientação de novos jogadores.
- [ ] Expandir as decisões estratégicas, minimissões e planejamento de investimentos.
- [ ] Refinar a experiência visual e a acessibilidade.

## Licença

Ainda não há uma licença definida neste repositório. A publicação não implica autorização automática de redistribuição ou uso comercial.

---

**Idealização:** Vinícius Goulart Alves.

> Nenhum ticket real foi ferido durante o desenvolvimento. PRs sem evidências, por outro lado, continuam sujeitos à análise.
