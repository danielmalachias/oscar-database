# Oscar - Exercícios MongoDB Respostas

**Nome do aluno:** Daniel Malachias

---

## Nível 1: Primeiros Passos

### Conhecendo a Base de Dados

**1.1 Quantos registros existem na coleção de indicados ao Oscar?**
* **Resposta:** 10889 registros
* **Comando:**
```javascript
  db.registros.countDocuments();
  ```

**1.2 Quais são as diferentes categorias de premiação que existem no banco de dados? Liste todas as categorias únicas.**
* **Resposta:** 92 registros
* **Comando:**
```javascript
  db.oscar_indicados.distinct("categoria");
  ```

**1.3 Qual foi o primeiro ano de cerimônia do Oscar registrado na base?**
* **Resposta:** 1928
* **Comando:**
```javascript
  db.registros.findOne();
  ```

**1.4 Qual foi o último ano de cerimônia registrado na base?**
* **Resposta:** 2024
* **Explicação:** O `.sort` organiza os dados em uma ordem e o `-1` garante que essa ordem será do maior (mais recente) para o menor (mais antigo). O `_id` diz para ele deixar em primeiro o id de maior valor, que consequentemente é o mais recente.
* **Comando:**
```javascript
  db.registros.find().sort({ _id: -1 }).limit(1);
  ```

**1.5 Quantas cerimônias do Oscar estão registradas no total?**
* **Resposta:** 96
* **Comando:**
```javascript
  db.registros.distinct("ano_cerimonia").length;
  ```

**1.6 Atualize os registros da tabela com os dados do Oscar 2025 e 2026 (pesquise os vencedores e adicione-os).**
* **Status:** Concluído

---

## Nível 2: Explorando Categorias

**2.1 Quantas indicações existem para cada categoria? Agrupe por categoria e ordene da mais frequente para a menos frequente.**
* **Resposta:** A com mais indicações é 'DIRECTING' (479 indicados) e a com menos indicação é 'AWARD OF COMMENDATION' (1 indicação).
* **Comando:**
```javascript
  db.registros.aggregate([
    {
      $group: {
        _id: "$categoria",
        total: {$sum: 1}
      }
    },
    { $sort: {total : -1} }
  ])
  ```

**2.2 Qual categoria teve mais indicações ao longo da história do Oscar?**
* **Resposta:** A com mais indicações é 'DIRECTING' com o total de 479 indicados.
* **Comando:**
```javascript
  db.registros.aggregate([
    {
      $group: {
        _id: "$categoria",
        total: {$sum: 1}
      }
    },
    { $sort: {total : -1} }
  ])
  ```

**2.3 Qual categoria teve menos indicações ao longo da história?**
* **Resposta:** A com menos indicação é 'AWARD OF COMMENDATION' com o total de 1 indicação.
* **Comando:**
```javascript
  db.registros.aggregate([
    {
      $group: {
        _id: "$categoria",
        total: {$sum: 1}
      }
    },
    { $sort: {total : 1} }
  ])
  ```

**2.4 A partir de que ano a categoria "ACTRESS" deixou de existir?** *(Dica: procure a última cerimônia com essa categoria)*
* **Resposta:** 1976
* **Comando:**
```javascript
  db.registros.find({ "categoria": "ACTRESS" }).sort({ "ano_cerimonia": -1 }).limit(1)
  ```

**2.5 Quais categorias existiam na primeira cerimônia (1928) e não existem mais hoje?**
* **Resposta:** OUTSTANDING PICTURE e ART DIRECTION
* **Comando:**
```javascript
  db.registros.distinct("categoria", { "ano_cerimonia": 2026 }); 
  db.registros.distinct("categoria", { "ano_cerimonia": 1929 });
  ```

**2.6 Liste todas as categorias que contêm a palavra "DIRECTING" no nome.**
* **Resposta:** 'DIRECTING', 'DIRECTING (Comedy Picture)', 'DIRECTING (Dramatic Picture)'
* **Comando:**
```javascript
  db.registros.distinct("categoria", { "categoria": /DIRECTING/ })
  ```

---

## Nível 3: Atores e Atrizes Famosos

### Natalie Portman

**3.1 Quantas vezes Natalie Portman foi indicada ao Oscar?**
* **Resposta:** 3 vezes
* **Comando:**
```javascript
  db.registros.countDocuments({ "nome_do_indicado": /Natalie Portman/ })
  ```

**3.2 Quantos Oscars Natalie Portman ganhou?**
* **Resposta:** 1 vez
* **Comando:**
```javascript
  db.registros.countDocuments({ 
    "nome_do_indicado": /Natalie Portman/, 
    "vencedor": "true" 
  })
  ```

**3.3 Em quais anos e por quais filmes Natalie Portman foi indicada?**
* **Resposta:** 'Closer' (2005); 'Black Swan' (2011); 'Jackie' (2017)
* **Comando:**
```javascript
  db.registros.find(
    { "nome_do_indicado": /Natalie Portman/ },
    { "ano_cerimonia": 1, "nome_do_filme": 1, "categoria": 1, "_id": 0 }
  )
  ```

**3.4 Liste todas as indicações de Natalie Portman mostrando: ano, categoria, filme e se venceu.**
* **Comando:**
```javascript
  db.registros.find(
    { "nome_do_indicado": /Natalie Portman/ },
    { "ano_cerimonia": 1, "categoria": 1, "nome_do_filme": 1, "vencedor": 1, "_id": 0 }
  )
  ```

### Viola Davis

**3.5 Quantas vezes Viola Davis foi indicada ao Oscar?**
* **Resposta:** 4 vezes
* **Comando:**
```javascript
  db.registros.countDocuments({ "nome_do_indicado": /Viola Davis/ })
  ```

**3.6 Quantos Oscars Viola Davis ganhou?**
* **Resposta:** 1 vez
* **Comando:**
```javascript
  db.registros.countDocuments({ 
    "nome_do_indicado": /Viola Davis/, 
    "vencedor": "true"
  })
  ```

**3.7 Por quais filmes Viola Davis foi indicada?**
* **Resposta:** Doubt; The Help; Fences; Ma Rainey's Black Bottom.
* **Comando:**
```javascript
  db.registros.find(
    { "nome_do_indicado": /Viola Davis/ },
    { "ano_cerimonia": 1, "nome_do_filme": 1, "categoria": 1, "_id": 0 }
  )
  ```

### Amy Adams

**3.8 Amy Adams já ganhou algum Oscar?**
* **Resposta:** Não
* **Comando:**
```javascript
  db.registros.find(
    { "nome_do_indicado": /Amy Adams/ },
    { "vencedor": true }
  )
  ```

**3.9 Quantas vezes Amy Adams foi indicada sem ganhar?**
* **Resposta:** 6 vezes
* **Comando:**
```javascript
  db.registros.countDocuments({ 
    "nome_do_indicado": /Amy Adams/
  })
  ```

### Denzel Washington

**3.10 Denzel Washington já ganhou algum Oscar?**
* **Resposta:** Sim
* **Comando:**
```javascript
  db.registros.countDocuments({ 
    "nome_do_indicado": /Denzel Washington/, 
    "vencedor": "true" 
  })
  ```

**3.11 Quantas vezes Denzel Washington foi indicado ao Oscar?**
* **Resposta:** 10 vezes
* **Comando:**
```javascript
  db.registros.countDocuments({ "nome_do_indicado": /Denzel Washington/ })
  ```

**3.12 Liste todos os Oscars que Denzel Washington ganhou (ano, categoria, filme).**
* **Comando:**
```javascript
  db.registros.find(
    { "nome_do_indicado": /Denzel Washington/, "vencedor": "true" },
    { "ano_cerimonia": 1, "nome_do_filme": 1, "categoria": 1, "_id": 0 }
  )
  ```

---

## Nível 4: Vencedores Históricos

**4.1 Quem ganhou o primeiro Oscar para Melhor Atriz (ACTRESS)? Em que ano e por qual filme?**
* **Resposta:** 'Janet Gaynor'
* **Comando:**
```javascript
  db.registros.findOne(
    { "categoria": "ACTRESS", "vencedor": "true" },
    { "ano_cerimonia": 1, "nome_do_indicado": 1, "nome_do_filme": 1, "_id": 0 },
    { sort: { "ano_cerimonia": 1 } }
  )
  ```

**4.2 Quem ganhou o primeiro Oscar para Melhor Ator (ACTOR)? Em que ano e por qual filme?**
* **Resposta:** 'Emil Jannings'
* **Comando:**
```javascript
  db.registros.findOne(
    { "categoria": "ACTOR", "vencedor": "true" },
    { "ano_cerimonia": 1, "nome_do_indicado": 1, "nome_do_filme": 1, "_id": 0 },
    { sort: { "ano_cerimonia": 1 } }
  )
  ```

**4.3 Quantos vencedores existem ao todo na base de dados?**
* **Resposta:** 2513 registros
* **Comando:**
```javascript
  db.registros.countDocuments({ "vencedor": "true" })
  ```

**4.4 Liste todos os filmes que ganharam o Oscar de Melhor Filme (categoria "OUTSTANDING PICTURE" ou "BEST PICTURE").**
* **Comando:**
```javascript
  db.registros.distinct("nome_do_filme", {
    "categoria": { "$in": ["OUTSTANDING PICTURE", "BEST PICTURE"] },
    "vencedor": "true"
  })
  ```

**4.5 Quantos filmes diferentes já ganharam o Oscar?**
* **Resposta:** 1358 filmes
* **Comando:**
```javascript
  db.registros.aggregate([
    { "$match": { "vencedor": "true" } },
    { "$group": { "_id": "$nome_do_filme" } },
    { "$count": "total_filmes_vencedores" }
  ])
  ```

---

## Nível 5: Análise de Indicações

**5.1 Quais atores/atrizes foram indicados mais de uma vez? Liste o nome e o número de indicações.**
* **Comando:**
```javascript
  db.registros.aggregate([
    { "$group": { "_id": "$nome_do_indicado", "total_indicacoes": { "$sum": 1 } } },
    { "$match": { "total_indicacoes": { "$gt": 1 } } },
    { "$sort": { "total_indicacoes": -1 } }
  ])
  ```

**5.2 Qual ator ou atriz tem o maior número de indicações na história do Oscar?**
* **Resposta:** 'Metro-Goldwyn-Mayer' com 64 indicações *(Nota: estúdio creditado como indicado)*
* **Comando:**
```javascript
  db.registros.aggregate([
    { "$group": { "_id": "$nome_do_indicado", "total_indicacoes": { "$sum": 1 } } },
    { "$sort": { "total_indicacoes": -1 } },
    { "$limit": 1}
  ])
  ```

**5.3 Quais atores foram indicados mais de 3 vezes mas nunca ganharam?**
* **Comando:**
```javascript
  db.registros.aggregate([
    { "$group": {
        "_id": "$nome_do_indicado",
        "total_indicacoes": { "$sum": 1 },
        "vitorias": { "$sum": { "$cond": [{ "$eq": ["$vencedor", "true"] }, 1, 0] } } } },
    { "$match": {
        "total_indicacoes": { "$gt": 3 },
        "vitorias": 0 } },
    { "$sort": { "total_indicacoes": -1 } }
  ])
  ```

**5.4 Encontre todos os artistas que foram indicados em categorias diferentes (ex: ator e diretor).**
* **Resposta:** Metro-Goldwyn-Mayer, Alex North, Walt Disney e mais.
* **Comando:**
```javascript
  db.registros.aggregate([
    { "$group": {
        "_id": "$nome_do_indicado",
        "categorias_distintas": { "$addToSet": "$categoria" } } },
    { "$project": {
        "_id": 1,
        "categorias_distintas": 1,
        "total_categorias": { "$size": "$categorias_distintas" } } },
    { "$match": {
        "total_categorias": { "$gt": 1 } } },
    { "$sort": { "total_categorias": -1 } }
  ])
  ```

**5.5 Quantos indicados têm exatamente 1 indicação na história?**
* **Resposta:** 5750 indicados
* **Comando:**
```javascript
  db.registros.aggregate([
    { "$group": {
        "_id": "$nome_do_indicado",
        "total_indicacoes": { "$sum": 1 } } },
    { "$match": { "total_indicacoes": 1 } },
    { "$count": "total_artistas_com_uma_indicacao" }
  ])
  ```

**5.6 Qual o maior números de indicados em um único ano?**
* **Resposta:** 1943 com 186 indicações.
* **Comando:**
```javascript
  db.registros.aggregate([
    { "$group": { 
        "_id": "$ano_cerimonia", 
        "total_indicados": { "$sum": 1 } } },
    { "$sort": { "total_indicados": -1 } },
    { "$limit": 1 }
  ])
  ```

---

## Nível 6: Análise de Filmes

### Toy Story

**6.1 A série de filmes Toy Story ganhou Oscars em quais anos?**
* **Resposta:** Toy Story 3 (2011) e Toy Story 4 (2020)
* **Comando:**
```javascript
  db.registros.find(
    { 
      "nome_do_filme": /Toy Story/, 
      "vencedor": "true" 
    },
    { "ano_cerimonia": 1, "nome_do_filme": 1, "categoria": 1, "_id": 0 }
  ).sort({ "ano_cerimonia": 1 })
  ```

**6.2 Quantas indicações a franquia Toy Story recebeu no total?**
* **Resposta:** 11 indicações
* **Comando:**
```javascript
  db.registros.countDocuments({ "nome_do_filme": /Toy Story/ })
  ```

**6.3 Em quais categorias os filmes Toy Story foram indicados?**
* **Resposta:** 'ANIMATED FEATURE FILM', 'BEST PICTURE', 'MUSIC (Original Musical or Comedy Score)', 'MUSIC (Original Song)', 'SOUND EDITING', 'WRITING (Adapted Screenplay)', 'WRITING (Screenplay Written Directly for the Screen)'
* **Comando:**
```javascript
  db.registros.distinct("categoria", { "nome_do_filme": /Toy Story/ })
  ```

### Crash

**6.4 Em qual edição do Oscar o filme "Crash" concorreu?**
* **Resposta:** Cerimônia 78 (2006)
* **Comando:**
```javascript
  db.registros.findOne(
    { "nome_do_filme": "Crash" },
    { "ano_cerimonia": 1, "cerimonia": 1, "_id": 0 }
  )
  ```

**6.5 Quantas indicações o filme "Crash" recebeu?**
* **Resposta:** 6 indicações
* **Comando:**
```javascript
  db.registros.countDocuments({ "nome_do_filme": "Crash" })
  ```

**6.6 "Crash" ganhou o Oscar de Melhor Filme?**
* **Resposta:** Sim
* **Comando:**
```javascript
  db.registros.find({
    "nome_do_filme": "Crash",
    "categoria": "BEST PICTURE",
    "vencedor": "true"
  })
  ```

### Central do Brasil

**6.7 O filme "Central do Brasil" aparece no banco de dados?**
* **Resposta:** Não aparece
* **Comando:**
```javascript
  db.registros.find({ "nome_do_filme": "Central do Brasil" })
  ```

**6.8 Se sim, quantas indicações "Central do Brasil" recebeu?**
* **Resposta:** O filme não aparece sob esse nome, porém, teve 2 indicações registradas como "Central Station".
* **Comando:**
```javascript
  db.registros.insertMany([
    {
      "ano_filmagem": 1998,
      "ano_cerimonia": 1999,
      "cerimonia": 71,
      "categoria": "FOREIGN LANGUAGE FILM",
      "nome_do_indicado": "Brazil",
      "nome_do_filme": "Central Station",
      "vencedor": "false"
    },
    {
      "ano_filmagem": 1998,
      "ano_cerimonia": 1999,
      "cerimonia": 71,
      "categoria": "ACTRESS IN A LEADING ROLE",
      "nome_do_indicado": "Fernanda Montenegro",
      "nome_do_filme": "Central Station",
      "vencedor": "false"
    }
  ])
  ```
