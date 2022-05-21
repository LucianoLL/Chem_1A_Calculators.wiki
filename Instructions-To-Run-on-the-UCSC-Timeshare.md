# What is the UCSC Timeshare

The UCSC timeshare is basically a computer/server on campus that all students have access to. It holds all the necessary components to run any of the programs. Everyone has their own personal space within the timeshare that only YOU have access to, although you'll need to know a few important aspects to effectively run these programs.

# How to access the timeshare

## Getting a "terminal"
To access the timeshare, you'll need access to your computer's "terminal" or any terminal for that matter. But for now, since most students have varying computers, and thus each computer has a different type of "terminal", I think, for now, I recommend everyone install the Chrome SSH Extension, click this link/ or copy-paste it to install it: https://chrome.google.com/webstore/detail/secure-shell/iodihamcpbpeioajjeobimgagajmlibd?hl=en-US

## Logging into your timeshare
Once you have installed the extension, you might be asking "What is this page?" or "What do I type?". Fear not, it's actually quite simple. For this example, we'll use **Sammy Slug** as an example. For the box that says _"username@hostname or free form text"_ just type your student ID from your email and @unix.ucsc.edu, so it'd be **"SSlug@unix.ucsc.edu"**. At this point, it should autofill the other two boxes that say _"username"_ and _"hostname"_, but if it doesn't you can fill them in. In the box that says _"username"_ you'd type your student ID, for example, **"SSlug"**, and for the other box that says _"hostname"_ you'd type the second half, for example, _"unix.ucsc.edu"_. After all that, you'd press the "Enter" key on your keyboard. You'll then be asked to type in a password, this would be either your UCSC Gold password or Blue password, try either one as I can't remember which one it is.

## Installing the program/programs
Congrats! You should have full access to your UCSC timeshare. Now to actually install the program, it might be a little tough for those who get easily intimidated by computers, but fear not as I'll guide you through it. What you want to do now is press the upper tab that reads **"<> Code"**, that'll send you the repository page to get the clone link. Once there, click the **green button that reads _"Code"_**, and a small dropdown menu will appear, make sure to select/click the tab that reads **"HTTPS"**. You'll see that there is a link that you can copy-paste, copy the link, and now switch tabs to the SSH extension/your timeshare. At that point you'll have to type the "_git clone_" space and the link that you copied, you can just right-click as the SSH extension already knows to paste when right-clicking. Now what you want to do is press the "enter" key on your keyboard, in which you'll see a bunch of wordy lines pop up, it's essentially telling you that it's downloading/cloning the repository. After all that, just type "_cd Chem_1A_Calculators_" and now you'll be inside the actual program.

## Now what?
You're now in the folder, with full access to all programs and calculators. I'll have other pages in this wiki with instructions on how to run all the programs that are at your disposal.

## One last thing
Since these programs are still a work in progress, you might notice some functions might be buggy, perhaps they give you a different result than what you expected, or just flat out don't run. I am currently one person coding this entire project, with the aid of one single chemistry professor to help me implement the necessary functions and logic to solve any chemistry question. I will continuously be improving and coding these calculators, if you are a UCSC student then you can tell your chemistry professor or TAs (since I can only assume they're the ones who told you about this program and I likely have communicated with them), or even leave a comment on this repository so that I can know what to fix. That's why it's also important to update this program at least every other week, or when you need to use these programs, to ensure you have full access to this program's features.

### How to update
While on your timeshare, assuming you just logged in, just type the following the respective order: "_cd Chem_1A_Calculators_" _press the "Enter" key_ "_git pull_". That's it, and if you are already in the Chem_1A_Calculators folder in your timeshare, then you'd type "_git pull_".
