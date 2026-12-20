# Como escrever a semana da ferramenta Stories Lucrativos

Cada semana fica em `semanas/AAAA-MM-DD.json`, onde a data é a **segunda-feira** da semana.
A ferramenta (index.html) lê esse arquivo sozinha. Se ele não existir, ela usa os textos de reserva que estão no index.html.

## Formato do arquivo
```json
{
 "produto": "id do produto (um dos ids do array PRODUTOS no index.html)",
 "nota": "1 frase explicando a escolha do produto da semana",
 "dias": {
  "1": {"img":"...","h":"...","b":"...","c":"...","k":"PALAVRA"},
  "2": {...}, "3": {...}, "4": {...},
  "5": {"img":"...","h":"...","b":"... de {de} por {preco}, só por 24h.","c":"Diga \"PALAVRA\" pra ter acesso agora","k":"PALAVRA","etapa":"Oferta · relâmpago 24h"},
  "6": {"img":"...","h":"frase de conexão","c":"figurinha sugerida"},
  "0": {"img":"...","h":"frase de conexão","c":"figurinha sugerida"}
 },
 "livres": [ {"tema":"...","img":"...","h":"...","b":"...","c":"...","k":"PALAVRA"} ]
}
```
Chaves dos dias: 1 = segunda ... 6 = sábado, 0 = domingo. `{preco}` e `{de}` são trocados pelo preço e o preço cheio do produto.

## Plano da semana (definido pela Aline)
- **Segunda a quarta (aquecimento):** falar do problema (seg), do resultado (ter) e avisar que amanhã abre (qua), SEM dizer o nome nem o que é o produto. Palavras: EU (seg), QUERO (ter), AVISA (qua).
- **Quinta (oferta, abertura):** o produto aparece. CTA "Pra [benefício], comenta PALAVRA" ou "Comenta PALAVRA que eu te mostro exatamente como eu faço".
- **Sexta (oferta relâmpago):** formato do story "Comprei seguidor 😬" da Stella: headline de choque ou confissão, prova com números reais, o que ela criou, "Vou liberar aqui de {de} por {preco}, só por 24h." e CTA `Diga "PALAVRA" pra ter acesso agora`.
- **Sábado e domingo (conexão):** sem venda. Ideia de foto dela + uma frase em que a audiência se reconheça + figurinha (enquete/caixinha).
- **Livres:** 2 a 3 stories novos pra usar fora de lançamento (destino AULA, GRUPO ou um material).

## Modelo da Stella Soragi (seguir sem tirar nem pôr)
- 1 story só: foto + headline + texto curto + palavra-chave.
- Headline de 1 linha (no máximo 2), com 1 emoji no fim: desejo, problema bem específico ou frase de impacto.
- A Aline achou algumas headlines sem graça e sem impacto emocional. Toda headline precisa mexer com a pessoa: culpa, alívio, medo de perder, vergonha boa, desejo, choque ou confissão. Fala do sentimento que ela tem no dia a dia ("ninguém compra", "o Pix não cai", "cansei de postar pra nada"), não só da informação. Exemplos que funcionam: "Comprei seguidor 😬", "Você não é ruim de venda 🫂", "Pare de se culpar por não vender 💔", "Que lindo, é o que todo mundo comenta mas ninguém compra? 😅". Evite headline que só descreve o assunto (ex.: "Dicas de precificação").
- Texto em bloco único (sem quebras de linha), 3 a 5 frases curtas. A primeira frase existe pra pessoa ler a segunda, a segunda pra ler a terceira ("opa, como assim?").
- Números e coisas concretas; tirar o peso ("sem lançamento, sem gravar vídeo").
- CTA com contexto e a palavra em MAIÚSCULA. Palavra curta, fácil de digitar, ligada ao produto ou de compromisso (EU QUERO).

## Linguagem
- Palavras simples, do dia a dia de mulheres de 25 a 55 anos com loja ou serviço (moda, semijoia, cosmético, crochê, confeitaria, emagrecimento): Pix, pedido, cliente que some, "vou pensar", "tá caro", "lindo/amei", contas da casa, grupo, direct, postar, curtida, seguidor.
- Nunca usar: transformar, jornada, publicar, descubra, jargão de marketing.
- Bordões da Aline (usar 1 ou 2 por semana, sem forçar): "Motivação de empreendedora adulta é vendas e Pix"; "Que lindo, é o que todo mundo comenta mas ninguém compra?"; "Fazer até dar certo"; "Vender não é postar, é ser estratégica"; "Eu não quero trabalhar até ficar velha"; "Dar desconto sem planejar não é estratégia, é desespero"; abrir o app do banco e ver saldo.
- Provas: só números reais da Aline: 29 mil alunas, 29 grupos de WhatsApp com mais de 8 mil pessoas, 88 mil seguidores, Rita (pano de prato) de R$ 176 pra R$ 1.813, Bia (semijoias) R$ 10 mil com 500 seguidores. Nunca inventar resultado.
- Link da aula gratuita: https://www.alinemelocursos.com.br/aulacompleta

## Escolha do produto
- Não repetir um produto das últimas 4 semanas (veja os arquivos anteriores).
- Considerar datas da semana (feriados, volta às aulas, Dia da Mulher, Páscoa, Dia das Mães etc.) e escolher o que faz mais sentido pra audiência naquele momento.
