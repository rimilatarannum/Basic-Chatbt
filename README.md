
def chat_bot():
    print("bot: what's your name?" )
    name = input("you: ")

    print(f" Bot : let's chat {name}")

    while True:
       human =input("you:")
       if human == "hello":
           print("bot: hi")

       elif human == "name":
           print("hello")

       elif human == "how are you?":
            print("i am fine")
       elif human == "good to have you":
            print("okay bye")
       elif human == "bye":
            print("bot : goodbye")
            break
       else:
            print("sorry i don't understand")

chat_bot()


