# Quiz.py Revisando conteudos basicos de python - condicionais, input, somatoria de pontos...

print(" Seja muito bem vinda ao quiz da Ingrid!")
answer_user = input("Vamos começar? (S/N)")
if answer_user !="S":
    quit() 
    #utilizo essa função pra encerrar o comando caso a resposta for diferente(!=)

score = 0

print("Começando...")

print("Qual meu time favorito? \n (A) Palmeiras \n (B) Corinthians \n (C) Mirassol \n")
answer_1 = input ("Resposta: ")
# O \n é utilizado para eu pular a linha, deixando a exibição organizada para o user

if answer_1 == "B":
    print("correto!") 
    score = score + 10 #aqui é matematica básica sempre que eu adicionar score+10 farei uma soma com uma nova pontuação    
else:
    print("Incorreto")

print("Em que ano eu fui pela primeira vez ao estádio? \n (A) 2014 \n (B) 2027 \n (C) 2025 \n")
answer_2 = input ("Resposta: ")

if answer_2 == "C": # famoso sinal de igualdade ==, que é diferente do = que é atribuição
    print("correto!")
    score = score + 10
else:
    print("Incorreto")


print("Qual meu signo? \n (A) Virgem \n (B) Leão \n (C) Áries \n")
answer_3 = input ("Resposta: ")

if answer_3 == "C":
    print("correto!")
    score = score + 10
else:
    print("Incorreto")


print("Qual é meu instrumento preferido? \n (A) Violino \n (B) Violão \n (C) Pandeiro \n")
answer_4 = input ("Resposta: ")

if answer_4 == "B":
    print("correto!")
    score = score + 10
else:
    print("Incorreto")


print("Qual o genêro musical que me acalma? \n (A) Rock \n (B) Música popular brasileira \n (C) Samba \n")
answer_5 = input ("Resposta: ")

if answer_5 == "B":
    print("correto!")
    score = score + 10
else:
    print("Incorreto")


print("Qual é a minha comida favorita? \n (A) Empada de frango \n (B) Costela \n (C) Rabada \n")
answer_6 = input ("Resposta: ")

if answer_6 == "A":
    print("correto!")
    score = score + 10
else:
    print("Incorreto")


print(f"Quiz acabou...Pontuação: {score}")

      
