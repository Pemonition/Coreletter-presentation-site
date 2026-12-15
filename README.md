# Coreletter — apresentação e entrega

Repositório público dos materiais estáticos do TCC da equipe Squaders. O produto C#/.NET está no [repositório Coreletter](https://github.com/Pemonition/Coreletter); este repositório contém a apresentação, guias e recursos de entrega, não a API.

## Entradas públicas

- [Entrega final — link único para a banca](https://coreletter-apresentacao.shimmeringoriole.chatgpt.site/entrega)
- [Apresentação](https://coreletter-apresentacao.shimmeringoriole.chatgpt.site/)
- [Apoio e backup audiovisual](https://coreletter-apresentacao.shimmeringoriole.chatgpt.site/apoio)
- [Guias da equipe](https://coreletter-apresentacao.shimmeringoriole.chatgpt.site/guias)
- [Mapa completo dos repositórios e pastas](https://github.com/Pemonition/Coreletter/blob/docs/repository-map-20261215/docs/MAPA-REPOSITORIOS.md)

## Estrutura e manutenção

| Caminho | Função |
| --- | --- |
| `dist/index.html` | Apresentação interativa, notas, edição e QR para a aplicação |
| `dist/entrega.html` | Portal final com alcance, visão profissional, links e limites acadêmicos |
| `dist/apoio.html` | Apoio audiovisual e pacote offline |
| `dist/hugo.html`, `davidy.html`, `henrique.html`, `lindomar.html` | Roteiros individuais |
| `dist/guias.html` | Índice dos roteiros |
| `dist/media/` | Mídia pública de demonstração e legendas |
| `dist/coreletter-kit-offline.zip` | Pacote offline publicado anteriormente |
| `.openai/hosting.json` | Identidade e configuração do Sites; não contém credenciais |

O site é buildless: edite os HTML em `dist/`. Não instale dependências para abrir ou apresentar. Para prévia local, execute `python -m http.server 5190 --directory dist` e abra o endereço impresso. A leitura dos HTML baixados funciona offline; recursos externos precisam de internet.

As [fontes históricas de geração HTML](https://github.com/Pemonition/Coreletter/tree/docs/html-mindmap-presentation-20261203/docs/apresentacao-html) foram preservadas no ramo original do produto. Elas geram uma versão-base anterior; não sobrescreva `dist/` sem reconciliar o apoio audiovisual e a entrega final posteriores.

## Relação com aprendizado e publicação

- Código/API/Worker: [Coreletter](https://github.com/Pemonition/Coreletter).
- Materiais históricos e mídia de estudo: [Coreletter-learning-archive](https://github.com/Pemonition/Coreletter-learning-archive), **privado**, com manifestos e release de preservação. Não é requisito de acesso para a banca.
- Sites e GitHub são destinos distintos. Commit/push no GitHub não comprova nem dispara por si só a publicação no Sites. O fluxo suportado preserva o project_id, sincroniza a origem, salva uma versão e publica para a audiência existente.
- O ramo `docs/delivery-map-20261215` também preserva `c95b6ac` (mídia/apoio) e `68fe6bb` (entrega), que estavam publicados no Sites mas não no GitHub deste repositório no início do inventário.

O pacote offline original não é regenerado automaticamente quando esta página de entrega muda. A opção de baixar HTML da entrega fornece a cópia atual dessa página.

## Limites

Comparação por regras é simulada, cobrança não é real e estimativas de custo/escala não são benchmarks. Guias de fala não estabelecem autoria individual. Evidências antigas continuam identificadas por data. A preservação não executa novamente o backend, não muda Render/Neon e não remove arquivos locais.
