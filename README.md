# 🎬 Desafio DIO – Banco de Dados (Trilha .NET)

Este repositório contém as **12 consultas SQL** solicitadas no desafio de banco de dados da **Digital Innovation One (DIO)**, no módulo da trilha **.NET**.

O objetivo é utilizar o banco de dados fornecido no arquivo `Script Filmes.sql` para realizar consultas envolvendo filmes, atores e gêneros.

---

## ✅ **Pré-requisitos**
Antes de executar as consultas:

1. Abra o **SQL Server Management Studio (SSMS)**
2. Execute o script `Script Filmes.sql`
3. Confirme que o banco **Filmes** foi criado com as tabelas:
   - Filmes
   - Atores
   - Generos
   - ElencoFilme
   - FilmesGenero

---

# 📌 **Consultas do Desafio**

## **1 - Buscar o nome e ano dos filmes**
SELECT Nome, Ano
FROM Filmes;

## **2 - Buscar o nome e ano dos filmes, ordenados por ano crescente**
SELECT Nome, Ano
FROM Filmes
ORDER BY Ano ASC;

## **3 - Buscar pelo filme "De Volta Para o Futuro" (nome, ano e duração)**
SELECT Nome, Ano, Duracao
FROM Filmes
WHERE Nome = 'De Volta Para o Futuro';

## **4 - Buscar os filmes lançados em 1997**
SELECT Nome, Ano
FROM Filmes
WHERE Ano = 1997;

## **5 - Buscar os filmes lançados após o ano 2000**
SELECT Nome, Ano
FROM Filmes
WHERE Ano > 2000;

## **6 - Buscar filmes com duração > 100 e < 150, ordenados pela duração**
SELECT Nome, Duracao
FROM Filmes
WHERE Duracao > 100 AND Duracao < 150
ORDER BY Duracao ASC;

## **7 - Quantidade de filmes lançados por ano, ordenando pela quantidade decrescente**
SELECT Ano, COUNT(*) AS QuantidadeFilmes
FROM Filmes
GROUP BY Ano
ORDER BY QuantidadeFilmes DESC;

## **8 - Buscar atores do gênero masculino (PrimeiroNome, UltimoNome)**
SELECT PrimeiroNome, UltimoNome
FROM Atores
WHERE Genero = 'M';

## **9 - Buscar atrizes (gênero feminino), ordenando por PrimeiroNome**
SELECT PrimeiroNome, UltimoNome
FROM Atores
WHERE Genero = 'F'
ORDER BY PrimeiroNome;

## **10 - Buscar o nome do filme e seu(s) gênero(s)**
SELECT f.Nome AS Filme, g.Genero
FROM Filmes f
JOIN FilmesGenero fg ON f.Id = fg.IdFilme
JOIN Generos g ON g.Id = fg.IdGenero;

## **11 - Buscar nome do filme e gênero "Mistério"**
SELECT f.Nome AS Filme, g.Genero
FROM Filmes f
JOIN FilmesGenero fg ON f.Id = fg.IdFilme
JOIN Generos g ON g.Id = fg.IdGenero
WHERE g.Genero = 'Mistério';

## **12 - Buscar nome do filme, atores e seus papéis**
SELECT f.Nome AS Filme,
       a.PrimeiroNome,
       a.UltimoNome,
       ef.Papel
FROM Filmes f
JOIN ElencoFilme ef ON f.Id = ef.IdFilme
JOIN Atores a ON a.Id = ef.IdAtor;
