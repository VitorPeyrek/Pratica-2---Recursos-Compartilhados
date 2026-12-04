# Pratica-2---Recursos-Compartilhados

# Laboratório 2 - Recursos Compartilhados e Condições de Corrida

Prática 2 da disciplina de Programação de Aplicações de Alto Desempenho. O programa demonstra a condição de corrida (race condition) em Python com threads que incrementam um contador compartilhado, comparando a execução sem proteção com a execução protegida por `threading.Lock`.

## Sobre o projeto

Cada thread executa 1.000 incrementos em uma variável global, seguindo o ciclo ler, modificar e escrever. Um atraso didático de 0,00001 s (`time.sleep`) é inserido após a leitura para tornar a falha visível. O teste roda de duas formas: sem Lock e com Lock.

## Resultados

| Configuração | Esperado | Sem Lock | Perda | Com Lock |
|---|---|---|---|---|
| 4 threads x 1.000 inc. | 4.000 | 1.000 | 3.000 (75,00%) | 4.000 |
| 7 threads x 1.000 inc. | 7.000 | 1.001 | 5.999 (85,70%) | 7.000 |

O valor sem Lock varia a cada execução.

## Conceitos demonstrados

- Condição de corrida em operações não atômicas.
- Exclusão mútua com `threading.Lock` e `with lock:`.
- `join()` apenas espera o fim das threads, não protege a seção crítica.
