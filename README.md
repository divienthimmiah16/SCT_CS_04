Keylogger using pynput
Overview
This Python script implements a simple keylogger using the pynput library. It listens for keyboard input and logs all keystrokes to a file named key_log.txt. The program captures both standard character keys and special keys (like Enter, Shift, etc.), making it a useful tool for educational purposes, debugging, or accessibility testing.
Features
 Records all keystrokes in real time
 Handles both character and special keys
 Saves logs to a persistent text file
 Lightweight and easy to run
Requirements
 Python 3.x
 pynput library
You can install the required library using pip:
pip install pynput
How It Works
 The script defines a function on_press that is triggered whenever a key is pressed.
 If the key is a printable character, it is appended to key_log.txt.
 If the key is a special key (e.g., Key.enter, Key.space), it is logged in square brackets.
 A keyboard.Listener is started to continuously monitor key presses.
Usage
To run the keylogger:
python keylogger.py
The script will run indefinitely until manually stopped (e.g., with Ctrl+C in the terminal). All keystrokes will be saved in key_log.txt in the same directory.
