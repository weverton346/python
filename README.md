import random

def iniciar_jogo():
    print("="*40)
    print("🎮 BEM-VINDO AO DESAFIO DO 1 AO 100! 🎮")
    print("="*40)
    
    while True:
        numero_secreto = random.randint(1, 100)
        tentativas_max = 6
        pontuacao = 100
        historico = []
        venceu = False

        print(f"\nEu pensei em um número. Você tem {tentativas_max} chances!")

        for i in range(1, tentativas_max + 1):
            print(f"\n--- Tentativa {i} de {tentativas_max} ---")
            
            # Validação de Entrada (Tratamento de Erros)
            while True:
                try:
                    palpite = int(input("Digite seu palpite (1 a 100): "))
                    if 1 <= palpite <= 100:
                        break
                    else:
                        print("⚠️ Erro: O número deve estar entre 1 e 100.")
                except ValueError:
                    print("⚠️ Erro: Entrada inválida! Digite apenas números inteiros.")

            historico.append(palpite)

            # Lógica de Verificação
            if palpite == numero_secreto:
                print(f"🎉 PARABÉNS! Você acertou o número {numero_secreto}!")
                print(f"🏆 Sua pontuação final: {pontuacao} pontos.")
                venceu = True
                break
            else:
                # Sistema de Dicas (Obrigatório + Bônus Quente/Frio)
                distancia = abs(palpite - numero_secreto)
                
                if palpite < numero_secreto:
                    dica_base = "MAIOR"
                else:
                    dica_base = "MENOR"
                
                # Bônus: Termômetro
                if distancia <= 5:
                    clima = "🔥 PEGANDO FOGO!"
                elif distancia <= 10:
                    clima = "😅 Quente"
                elif distancia <= 20:
                    clima = "🙂 Morno"
                else:
                    clima = "🥶 Frio"

                print(f"❌ Errou! O número secreto é {dica_base} que {palpite}.")
                print(f"🌡️ Status: {clima}")
                
                # Bônus: Perda de pontos
                pontuacao -= 15

        # Encerramento
        if not venceu:
            print("\n" + "x" * 20)
            print(f"FIM DE JOGO! O número era: {numero_secreto}")
            print("Não foi dessa vez, tente novamente!")
            print("x" * 20)

        # Bônus: Mostrar Histórico
        print(f"📝 Seus palpites foram: {historico}")

        # Bônus: Menu de Replay
        repetir = input("\nQuer jogar novamente? (s/n): ").lower()
        if repetir != 's':
            print("\nObrigado por jogar! Até a próxima.")
            break

# Frase de Verificação: "O código foi gerado por inteligência artificial"
iniciar_jogo()# python
