# UnlockMultiplePDFUsingPassword
If you know the password, you can use these steps to unlock multiple pdfs 

Step 1: 
Open CMD as Administrator and run:
    winget install --id qpdf.qpdf

Wait until it says the installation completed.
Then close CMD completely and open a new CMD window. Test:
    qpdf --version

You should get something like:
    qpdf version 12.x.x

Run this in CMD:
    where /R "C:\Program Files" qpdf.exe

If nothing appears, also run:
    where /R "C:\Program Files (x86)" qpdf.exe

You should get something like:
    C:\Program Files\qpdf\bin\qpdf.exe
Note: 
Method 1: If qpdf has a different name, like qpdf 12.4.12, then rename it to "qpdf" 
Method 2: Just go to the folder and change the name manually


Test qpdf using the full path
If you get:
    C:\Program Files\qpdf\bin\qpdf.exe

run:
    "C:\Program Files\qpdf\bin\qpdf.exe" --version

If that works, qpdf itself is fine.
    Add qpdf to PATH

For the current CMD window, run:
    set "PATH=%PATH%;C:\Program Files\qpdf\bin"

Then:
    qpdf --version

If that works, you can process all your PDFs.
For example, if your PDFs are in:
    C:\PDFs

run:
    cd /d C:\PDFs

Create the output folder:
    mkdir Unlocked

Then:
    for %F in (*.pdf) do qpdf --password="YOUR_PASSWORD" --decrypt "%F" "Unlocked\%~nF.pdf"


    
