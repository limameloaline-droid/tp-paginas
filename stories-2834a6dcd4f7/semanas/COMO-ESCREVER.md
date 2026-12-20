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

## Plano da semana (estrutura dos stories da Stella Soragi, PDF "Conteúdos do lançamento")
- **Segunda (aquecimento, problema):** headline com o medo da cliente entre aspas, nas palavras dela (ex.: "e se ela virar seletiva?" 😱), ou resultado inusitado. Sem dizer o produto. CTA: Me responde "EU".
- **Terça (aquecimento, resultado):** headline curtíssima com resultado real, sem dizer que é aluna (ex.: "R$ 1.813 com pano de prato 😳", "500 seguidores, R$ 10 mil 🤯"). Sem dizer o produto. CTA: Me responde "QUERO".
- **Quarta (pré-lançamento):** "Abre amanhã 🔴" ou o medo entre aspas + "agora finalmente criei forma. Eu abro AMANHÃ. Quem está na lista entra primeiro, no preço de estreia". CTA: Me responde "AVISA" aqui que eu te coloco na lista.
- **Quinta (lançamento):** "Finalmente chegou!!! 🎉" / "No ar!!! 🔥". "O [produto] tá no ar." + promessa concreta com as palavras da audiência + "preço de estreia: de {de} por {preco}". CTA: Comenta "PALAVRA" que eu te mando o link agora.
- **Sexta (fechamento):** "Essa é a última vez 💔". "Sou muito grata por cada uma que entrou nesses dias. De verdade. Mas ... encerra HOJE, e quando encerrar, {preco} vira {de}." CTA: Comenta "PALAVRA" pra entrar antes de fechar.
- **Sábado e domingo (conexão):** sem venda. Ideia de foto dela + uma frase em que a audiência se reconheça + figurinha.
- **Livres:** 2 a 3 stories novos fora de lançamento (destino AULA, GRUPO ou um material).
- Palavra-chave sempre entre aspas e em MAIÚSCULA na chamada. Mensagem do direct no estilo: "Aqui está o link do [produto] com o preço de estreia (de X por Y) 👇 [link] ✅".

## Ganchos (a Aline reprovou ganchos fracos)
Toda headline curta (2 a 7 palavras de preferência) e de um destes tipos:
1. **Medo/fala da cliente entre aspas:** "vendo tanto e não sobra nada?" 😱
2. **Contraintuitivo:** "Pare de postar todo dia 😬", "Não mande o preço de primeira 🤐", "Comprei seguidor 😬".
3. **Resultado real sem dizer que é aluna:** "R$ 3.500 em 7 dias 🐴", "R$ 29 mil em setembro vendendo pra cavalo 🐴", "De R$ 300 pra R$ 770 por semana 👗", "CLT e dois perfis vendendo toda semana 😳".
4. **Coisa inusitada da Aline:** "Eu vendia moto antes de ensinar Instagram 🏍️", "Baixei de R$ 67 pra R$ 27 😬", "Vendi 10 vagas de R$ 697 em outubro 💸".
5. **Anúncio seco de lançamento:** "Abre amanhã 🔴", "Finalmente chegou!!! 🎉", "Essa é a última vez 💔".
Nunca headline que só descreve o assunto.

## Linguagem
- Palavras simples, do dia a dia de mulheres de 25 a 55 anos com loja ou serviço (moda, semijoia, cosmético, crochê, confeitaria, emagrecimento): Pix, pedido, cliente que some, "vou pensar", "tá caro", "lindo/amei", contas da casa, grupo, direct, postar, curtida, seguidor.
- Nunca usar: transformar, jornada, publicar, descubra, jargão de marketing.
- Bordões da Aline (usar 1 ou 2 por semana, sem forçar): "Motivação de empreendedora adulta é vendas e Pix"; "Que lindo, é o que todo mundo comenta mas ninguém compra?"; "Fazer até dar certo"; "Vender não é postar, é ser estratégica"; "Eu não quero trabalhar até ficar velha"; "Dar desconto sem planejar não é estratégia, é desespero"; abrir o app do banco e ver saldo.
- Provas: só números reais da Aline: 29 mil alunas, 29 grupos de WhatsApp com mais de 8 mil pessoas, 88 mil seguidores, Rita (pano de prato) de R$ 176 pra R$ 1.813, Bia (semijoias) R$ 10 mil com 500 seguidores. Nunca inventar resultado.
- Link da aula gratuita: https://www.alinemelocursos.com.br/aulacompleta

## Escolha do produto
- Não repetir um produto das últimas 4 semanas (veja os arquivos anteriores).
- Considerar datas da semana (feriados, volta às aulas, Dia da Mulher, Páscoa, Dia das Mães etc.) e escolher o que faz mais sentido pra audiência naquele momento.
