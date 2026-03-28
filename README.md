# listas-python
# ============================================
# TUTORIAL COMPLETO: LISTAS EM PYTHON
# ============================================

# --------------------------------------------
# 1. O QUE É UMA LISTA?
# --------------------------------------------
# Lista é uma estrutura que armazena vários valores em uma única variável.

lista = [1, 2, 3, 4, 5]
print(lista)


# --------------------------------------------
# 2. TIPOS DIFERENTES NA LISTA
# --------------------------------------------
# Python permite misturar tipos

lista_mista = [10, "texto", 3.14, True]
print(lista_mista)


# --------------------------------------------
# 3. ACESSANDO ELEMENTOS
# --------------------------------------------
# Índices começam em 0

print(lista[0])  # primeiro elemento
print(lista[2])  # terceiro elemento

# Índices negativos (de trás pra frente)
print(lista[-1])  # último elemento


# --------------------------------------------
# 4. FATIAMENTO (SLICING)
# --------------------------------------------

lista = [10, 20, 30, 40, 50]

print(lista[1:4])   # do índice 1 ao 3
print(lista[:3])    # do início até índice 2
print(lista[2:])    # do índice 2 até o fim
print(lista[::2])   # pula de 2 em 2


# --------------------------------------------
# 5. ALTERANDO VALORES
# --------------------------------------------

lista = [1, 2, 3]
lista[1] = 99
print(lista)


# --------------------------------------------
# 6. ADICIONANDO ELEMENTOS
# --------------------------------------------

lista = [1, 2, 3]

lista.append(4)        # adiciona no final
lista.insert(1, 10)    # adiciona na posição 1

print(lista)


# --------------------------------------------
# 7. REMOVENDO ELEMENTOS
# --------------------------------------------

lista = [1, 2, 3, 4, 5]

lista.remove(3)   # remove o valor 3
lista.pop()       # remove o último
lista.pop(1)      # remove pelo índice

print(lista)


# --------------------------------------------
# 8. TAMANHO DA LISTA
# --------------------------------------------

lista = [1, 2, 3, 4]
print(len(lista))


# --------------------------------------------
# 9. PERCORRENDO LISTAS (LOOP)
# --------------------------------------------

lista = [10, 20, 30]

for item in lista:
    print(item)

# Com índice
for i in range(len(lista)):
    print(i, lista[i])


# --------------------------------------------
# 10. VERIFICANDO EXISTÊNCIA
# --------------------------------------------

lista = [1, 2, 3]

print(2 in lista)   # True
print(5 in lista)   # False


# --------------------------------------------
# 11. ORDENANDO LISTAS
# --------------------------------------------

lista = [5, 2, 8, 1]

lista.sort()              # crescente
print(lista)

lista.sort(reverse=True)  # decrescente
print(lista)


# --------------------------------------------
# 12. COPIANDO LISTAS
# --------------------------------------------

lista1 = [1, 2, 3]

lista2 = lista1.copy()
lista3 = lista1[:]   # outra forma

print(lista2, lista3)


# --------------------------------------------
# 13. LISTAS DENTRO DE LISTAS
# --------------------------------------------

matriz = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

print(matriz[0][1])  # acessa o número 2


# --------------------------------------------
# 14. LIST COMPREHENSION (AVANÇADO)
# --------------------------------------------

# Forma simples
lista = [1, 2, 3, 4]
nova = [x * 2 for x in lista]
print(nova)

# Com condição
pares = [x for x in lista if x % 2 == 0]
print(pares)


# --------------------------------------------
# 15. MÉTODOS IMPORTANTES RESUMO
# --------------------------------------------

lista = [3, 1, 2]

lista.append(4)       # adiciona
lista.insert(0, 10)   # insere
lista.remove(1)       # remove valor
lista.pop()           # remove último
lista.sort()          # ordena
lista.reverse()       # inverte

print(lista)


# --------------------------------------------
# FIM DO TUTORIAL
# --------------------------------------------