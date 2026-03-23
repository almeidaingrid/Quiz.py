import os
import sys

def exibir_nome_do_programa():
    print("\n" + "="*40)
    print("  Seja muito bem-vinda ao Quiz da Ingrid!  ")
    print("="*40 + "\n")

def finalizar_app():
    # Limpa a tela (funciona em Windows, Linux e Mac)
    os.system("cls" if os.name == "nt" else "clear")
    print("\nTudo bem, até mais! Volte quando quiser! ")
    sys.exit(0)   # ou quit() — ambos funcionam bem aqui

def main():
    exibir_nome_do_programa()

    resposta = input("Vamos começar? (S/N): ").strip().upper()

    if resposta != "S":
        finalizar_app()

    # Se chegou aqui → a pessoa digitou S (ou algo que começa com S)
    print("\nÓtimo! Vamos lá...\n")

    score = 0

    # Pergunta 1
    print("1. Qual é o meu time favorito?")
    print("   (A) Palmeiras")
    print("   (B) Corinthians")
    print("   (C) Mirassol\n")
    answer_1 = input("Resposta: ").strip().upper()

    if answer_1 in ["B", "CORINTHIANS"]:
        print("Correto! ")
        score += 10
    else:
        print("Incorreto... :(")

    # Pergunta 2
    print("\n2. Em que ano eu fui pela primeira vez ao estádio?")
    print("   (A) 2014")
    print("   (B) 2027")
    print("   (C) 2025\n")
    answer_2 = input("Resposta: ").strip().upper()

    if answer_2 == "C":
        print("Correto! ")
        score += 10
    else:
        print("Incorreto...")

    # Pergunta 3
    print("\n3. Qual é o meu signo?")
    print("   (A) Virgem")
    print("   (B) Leão")
    print("   (C) Áries\n")
    answer_3 = input("Resposta: ").strip().upper()

    if answer_3 in ["C", "ÁRIES", "ARIES"]:
        print("Correto!")
        score += 10
    else:
        print("Incorreto...")

    # Pergunta 4
    print("\n4. Qual é o meu instrumento preferido?")
    print("   (A) Violino")
    print("   (B) Violão")
    print("   (C) Pandeiro\n")
    answer_4 = input("Resposta: ").strip().upper()

    if answer_4 in ["B", "VIOLÃO", "VIOLAO"]:
        print("Correto! ")
        score += 10
    else:
        print("Incorreto...")

    # Pergunta 5
    print("\n5. Qual gênero musical me acalma?")
    print("   (A) Rock")
    print("   (B) Música popular brasileira")
    print("   (C) Samba\n")
    answer_5 = input("Resposta: ").strip().upper()

    if answer_5 in ["B", "MPB", "MÚSICA POPULAR BRASILEIRA"]:
        print("Correto! ♫")
        score += 10
    else:
        print("Incorreto...")

    # Pergunta 6
    print("\n6. Qual é a minha comida favorita?")
    print("   (A) Empada de frango")
    print("   (B) Costela")
    print("   (C) Rabada\n")
    answer_6 = input("Resposta: ").strip().upper()

    if answer_6 in ["A", "EMPADA", "EMPADA DE FRANGO"]:
        print("Correto! ")
        score += 10
    else:
        print("Incorreto...")

    # Resultado final
    os.system("cls" if os.name == "nt" else "clear")  # limpa tela antes do resultado
    exibir_nome_do_programa()

    print(f"Quiz finalizado!")
    print(f"Sua pontuação: {score} / 60 pontos\n")

    if score == 60:
        print("PERFEITO! Você me conhece muito bem! ")
    elif score >= 40:
        print("Muito bom! Você acertou bastante! ")
    elif score >= 20:
        print("Deu pra tirar de letra algumas... rs")
    else:
        print("Precisamos passar mais tempo juntas hein?! ")

    print("\nObrigada por jogar! Até a próxima! ")

# Inicia o programa
if __name__ == "__main__":
    main()
