# AI-CHATBOT-
# AI Chatbot 🤖

This is a simple GUI-based AI Chatbot built using Python and Tkinter.

## Features
- Interactive chat interface
- Predefined intelligent responses
- Easy to use

## Tech Stack
- Python
- Tkinter

## How to Run
1. Install Python
2. Run: python chatbot.py

## Author
Himanshu
import tkinter as tk

def send():
    user_input = entry.get()
    chat.insert(tk.END, "You: " + user_input + "\n")

    if "hi" in user_input.lower():
        response = "Hello! कैसे हो?"
    elif "name" in user_input.lower():
        response = "I am your AI Chatbot 🤖"
    else:
        response = "Sorry, मुझे समझ नहीं आया"

    chat.insert(tk.END, "Bot: " + response + "\n\n")
    entry.delete(0, tk.END)

root = tk.Tk()
root.title("AI Chatbot")

chat = tk.Text(root, height=15, width=50)
chat.pack()

entry = tk.Entry(root, width=40)
entry.pack()

btn = tk.Button(root, text="Send", command=send)
btn.pack()

root.mainloop()
