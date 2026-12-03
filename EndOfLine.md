### Windows vs MacOS vs Linux End Of Line (EOL) behaviour

Windows - CRLF - \r\n
MacOS & Linux - LF - \n

Can throw a warning in git:
warning: in the working copy of 'agents/Group037/backend.py', CRLF will be replaced by LF the next time Git touches it

Typically git converts files to CRLF on windows and when a new file is created in windows it uses CRLF as default
By default git will do "Checkout Windows-style, commit Unix-style", meaning all files are kept LF remotely but when you are working on them CRLF is used.