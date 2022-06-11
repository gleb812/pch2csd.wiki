This is a step-by-step instruction how to install Python and use **pch2csd** on
a Windows PC.

## Installing Python and pch2csd

Install Git for Windows:

1. Get a 64-bit installer, URL: [https://git-scm.com/](https://git-scm.com/)
2. Use default installation options
    - (Optional) Uncheck “Git GUI here” on the component selection screen —
      personal preference, I don't know what this is
3. You'll need to click through a couple more screens, just select default
   unless you know exactly what you want.

Install Python:

1. Get an installer, URL:
   [https://www.python.org/downloads/](https://www.python.org/downloads/)
2. Open it and click “Customize installation”
3. Ensure all boxes are checked
    - (Optionial) Uncheck “py launcher” — personal preference, I don't know what
      this is
4. Click “Next”
5. Enable the following “Advanced Options”
    - Install for all users
    - Add Python to environment variables
    - Precompile standard library
6. Click “Install”

At this point you might need to restart your computer. Or re-login. Or neither
if you're lucky.

To install **pch2csd**:

1. Open *Command Prompt*
    - For example, by pressing “Windows” key and typing “cmd”
2. Paste the following command into it and press “Enter”:
   `pip install -U git+https://github.com/gleb812/pch2csd.git`
    - If you see a warning stating “you are using pip version X; however,
      version Y is available” — ignore it.

Test the installation by entering the command below — you should see an
elephant.

```cmd
python -m pch2csd -e
```

## Using on Windows

**pch2csd** is a console utility, you need to input commands into a prompt in
order to make it work.

Let's say you have a G2 patch on your desktop. Open **cmd** and enter a couple commands.

1. Move into the Desktop folder:
   ```cmd
   cd %HOME%\Desktop
   ```
2. Convert your patch (of course, you can replace *patch_name.pch2* with your
   patch's name):
   ```cmd
   cd %HOME%\Desktop
   python -m pch2csd patch_name.pch2
   ```

On success you should see a confirmation message like this:

```
conversion done, created file: C:\Users\login\Desktop\patch_name.pch2.csd
```

The tool generated a Csound file that hopefully sounds like your Nord Modular.
