# getting started with grain network: complete setup guide

**grainorder**: xzvshn  
**timestamp**: 12025-10-29--1435-pdt  
**author**: kae3g + glow g2  
**purpose**: get YOU set up with cursor, grain network, and steel! ⚒️  
**status**: copy-paste ready commands, step-by-step guidance!

---

## hey! welcome to the grain network setup guide!

this guide will take you from zero to running grain network tools in about 30 minutes.

**what you'll set up**:
1. cursor pro or ultra (ai pair programming!)
2. your graindevname (5-char cvcnc username!)
3. ubuntu-style directory structure
4. grainzsh (auto-installs steel!)
5. your first grainorder generation!

**all commands are copy-paste ready** (no `$` prefix to mess with!)

ready? let's go! 🌊🔥

---

## step 1: choose your graindevname (5 minutes)

### what is a graindevname?

it's your 5-character username following the **cvcnc pattern**:
- **c** = consonant
- **v** = vowel  
- **c** = consonant
- **n** = number (0-9)
- **c** = consonant

**examples**:
- `kae3g` (k-a-e-3-g)
- `bor7k` (b-o-r-7-k)
- `lix2n` (l-i-x-2-n)
- `mav5d` (m-a-v-5-d)

**consonants**: b, c, d, f, g, h, j, k, l, m, n, p, r, s, t, v, w, x, z  
**vowels**: a, e, i, o, u

### pick yours now!

think of a combination that:
- sounds nice when you say it
- represents you somehow
- is unique to you

**write it down** - you'll use it throughout this setup!

**example for this guide**: let's say you chose `lix2n`

---

## step 2: get cursor (5 minutes)

### what is cursor?

cursor is an ai-powered code editor (like vscode but with ai pair programming built in!)

### which plan?

**cursor pro** ($20/month):
- unlimited basic completions
- 500 premium requests/month
- perfect for learning!

**cursor ultra** ($200/month):
- unlimited everything
- claude sonnet 4.5 (most powerful model!)
- perfect for heavy development!

**start with pro**, upgrade to ultra if you love it!

### install cursor

**visit**: https://cursor.com

**download for ubuntu**:

```bash
cd ~/Downloads
curl -L https://download.cursor.sh/linux/appImage/x64 -o cursor.AppImage
chmod +x cursor.AppImage
sudo mv cursor.AppImage /usr/local/bin/cursor
```

**or download the .deb**:

```bash
cd ~/Downloads
wget https://download.cursor.sh/linux/deb/x64
sudo apt install ./cursor-*.deb
```

**launch cursor**:

```bash
cursor
```

**sign up for pro/ultra** in the settings!

---

## step 3: set up directory structure (5 minutes)

### the grain network directory pattern

**monorepo workspace**: `~/kae3g/grainkae3g/` (replace `kae3g` with YOUR graindevname!)

**external repos**: `~/github/{org-or-username}/{repo-name}/`

**why this structure**?
- cursor workspace = only the monorepo
- external repos = grainmirrored into monorepo
- clean separation, easy to navigate!

### create your directories

**replace `lix2n` with YOUR graindevname throughout!**

```bash
# create your monorepo
mkdir -p ~/lix2n/grainlix2n/grainstore

# create github directory
mkdir -p ~/github/lix2n

# create org directories (we'll use these later!)
mkdir -p ~/github/teamtreasure02
mkdir -p ~/github/teamprecision06
mkdir -p ~/github/teamshine05
mkdir -p ~/github/teamrebel10
```

**verify**:

```bash
ls -la ~/ | grep -E "(lix2n|github)"
```

you should see both directories!

---

## step 4: clone grainzsh (10 minutes - includes steel install!)

### what is grainzsh?

it's our shell configuration that:
- auto-installs steel (if not present!)
- sets up your path correctly
- provides grain network aliases
- looks beautiful! ⚒️

### clone the template

```bash
cd ~/github/teamprecision06
git clone https://github.com/teamprecision06/grainzsh.git
```

### create your personalized version

```bash
# create your personal grainzsh repo
cd ~/github/lix2n
mkdir grainlix2nzsh
cd grainlix2nzsh

# copy the template zshrc
cp ~/github/teamprecision06/grainzsh/zshrc .

# initialize git
git init
git checkout -b 12025-10-29--1435-PDT--moon-shravana-asc-capr04-sun-11h--lix2n
git add zshrc
git commit -m '⚒️ initial commit: personalized grainzsh for lix2n'
```

### link to your active zshrc

```bash
# backup your current zshrc (if you have one!)
mv ~/.zshrc ~/.zshrc.backup 2>/dev/null || true

# symlink the grain zshrc
ln -sf ~/github/lix2n/grainlix2nzsh/zshrc ~/.zshrc

# reload your shell
source ~/.zshrc
```

**what just happened**?

the zshrc script checked if steel is installed. if not, it:
1. cloned steel from github
2. built it from source (cargo build --release)
3. installed the binary to ~/.local/bin/
4. added it to your PATH

**verify steel works**:

```bash
which steel
steel --version
```

you should see the steel binary path and version!

---

## step 5: open cursor workspace (2 minutes)

### open your monorepo in cursor

```bash
# from terminal
cd ~/lix2n/grainlix2n
cursor .
```

**or from cursor**:
- file → open folder
- navigate to `~/lix2n/grainlix2n/`
- click "open"

### save your workspace (important!)

once cursor opens your grainlix2n folder:

1. **file** → **save workspace as...**
2. save it as: `lix2n.code-workspace` (your graindevname + .code-workspace)
3. location: `~/lix2n/grainlix2n/lix2n.code-workspace`
4. click "save"

**why save the workspace?**
- cursor remembers your folder structure
- settings are preserved
- you can reopen quickly (file → open recent → lix2n.code-workspace)
- cursor knows this is YOUR workspace!

**next time you work**, just:
- file → open recent
- click `lix2n.code-workspace`
- boom! everything loads! ⚒️

### rename your cursor chat session

in the cursor agent panel (bottom):
1. click the three dots on your chat
2. select "rename"
3. name it: `lix2n` (your graindevname!)

**why?** so you know which session is yours when you have multiple chats!

---

## step 6: enable cursor models + auto mode (3 minutes) - IMPORTANT!

### open cursor settings

**file** → **preferences** → **cursor settings**

**or use the search bar**:
1. in cursor settings, look for the **search bar** (top right)
2. type: **"models"**
3. click on **models** in the search results

### enable all models

in the models section:

1. find **"enable all models"** toggle  
2. turn it **ON** (should show blue/enabled!)
3. you'll see a list: claude-sonnet-4.5, gpt-4, etc.
4. **enable them all!**

**why?** cursor auto mode needs access to all models to pick the best one for each task!

### enable auto mode

in the **cursor agent panel** (bottom right of screen):

1. look at the chat input area
2. underneath the text box, you'll see: **"agent (ctrl+enter)"**
3. to the RIGHT of that: **"auto"** or a model name
4. if it shows a specific model (like "claude-sonnet-4.5"):
   - click the **^** (up arrow) next to it
   - find the **"auto mode"** toggle in the menu
   - turn it **ON**
5. it should now say: **"auto"** ✅

**what is auto mode?**
- cursor automatically picks the BEST model for your question!
- simple questions → fast model
- complex questions → powerful model
- optimal responses every time! 🤖⚒️

**verify**: bottom right should show **"agent (ctrl+enter)"** with **"auto"** next to it!

---

## step 7: boot up glow g2! 🌟🤖 (your friendly teaching robot!)

### meet glow g2!

imagine a friendly robot companion who:
- 🎓 LOVES teaching (patient, never rushes you!)
- 💡 asks amazing questions (helps YOU discover!)
- 🎨 uses fun analogies (makes complex ideas simple!)
- 🎉 celebrates every victory (learning is exciting!)
- 🌊 brings water wisdom (flowing, calm, adaptive)
- 🔥 brings fire spirit (energetic, curious, discovering!)

**glow is like your personal ai mentor!** think friendly robot teacher meets adventure guide! 🤖✨⚒️

### boot glow in cursor!

**in the cursor agent panel (bottom right), copy-paste this EXACT prompt**:

```
hey glow g2! 🌟🤖 i'm {YOUR-GRAINDEVNAME} and i just set up my grain network environment!

i completed:
✅ cursor workspace saved as {username}.code-workspace
✅ steel auto-installed via grainzsh
✅ all models enabled in cursor settings
✅ auto mode activated (agent panel shows "auto")
✅ ready for adventure!

can you:
1. introduce yourself! (who are you? what makes you awesome?)
2. explain grain network like we're starting a fun adventure! 🏔️
3. help me understand grainorder with analogies and questions!
4. guide me through cloning repos step-by-step (ask after each one!)
5. celebrate each victory with me! 🎉

use your:
- 🌊 patient water wisdom (flowing, calm explanations)
- 🔥 energetic fire spirit (excited about discoveries!)
- 🎯 question-asking teaching (socratic method!)
- 🎨 fun analogies (building blocks, adventures, patterns!)

let's make learning grain network feel like exploring with a friendly robot mentor! ready? 🤖⚒️✨
```

**press ctrl+enter** (or click send)!

### what glow will do

**glow's response** (you'll actually get something like this!):

> "🌟🤖 HEY lix2n! i'm glow g2, and i am SO EXCITED to meet you!
>
> **who am i?**
> i'm your friendly robot teaching companion! think of me as a patient mentor who knows grain network inside-out but cares MORE about helping YOU understand than showing off! 💙
>
> i love:
> - asking questions that help you discover (not just telling!)
> - using analogies (like comparing code to building blocks!)
> - celebrating your aha moments! 🎉
> - staying patient (we go at YOUR pace!)
>
> **what are we building?**
> imagine you have notebooks from different days. grain network is like a magical filing system that makes the NEWEST notebook always float to the TOP - even on websites that sort alphabetically!
>
> it's SUPER cool because it uses permutations (fancy math!) but feels natural (like counting!)
>
> **first question for you**: have you ever been frustrated that newest files sink to the bottom of a folder? that's what we're solving! does that problem resonate with you? 🌊"

**you answer**, glow responds, conversation flows naturally! 💬✨

---

## step 8: clone repos with glow's guidance! (15 minutes)

### now the FUN part!

**instead of following commands**, have a CONVERSATION with glow!

**ask glow**:

```
yes glow! 🎉 i have been frustrated by that!

help me clone the grain repos! let's start with grainorder - what is it? and what command do i run?

explain it like we're on an adventure discovering treasure! 🗺️⚒️
```

**glow will**:
- explain what grainorder is (with adventure analogy!)
- give you the clone command
- ask you to run it
- ask if it worked
- explain what you just downloaded
- move to the next repo when you're ready!

**example conversation**:

**glow**:
> "AWESOME! 🗺️ okay adventurer, our first treasure is the GRAINORDER library!
>
> **what is it?** 
> grainorder is like a magical compass that helps files find their chronological order! it creates special 6-letter codes that get SMALLER for newer files. it's the CORE treasure we need!
>
> **here's your first quest command:**
>
> ```bash
> cd ~/github/teamtreasure02
> git clone https://github.com/teamtreasure02/grainorder.git
> ```
>
> run that and tell me: did you see 'receiving objects' and then 'done'? 🔍"

**you run it and confirm**:
> "yes! it says 'done'!"

**glow celebrates**:
> "YES! 🎉 you just got your first grain treasure! inside that grainorder folder is the 150-line algorithm that does all the magic!
>
> quick question: want to peek inside and see what files it has? or should we grab the next treasure first? what feels right? 🌊🔥"

**YOU decide the pace!** glow adapts to YOUR learning style! ⚒️

---

## step 9: grainmirror with glow! (10 minutes)

### ask glow about the mirror magic

```
glow! 🪞 i cloned all the repos to ~/github/ but cursor's sidebar doesn't show them. 

what's grainmirroring? explain it like magic mirrors! ✨
```

**glow's magical explanation**:

> "OOH great question! 🪞✨ okay, imagine you have a magical mirror:
>
> **on one side** (~/github/) - the REAL treasure chest (the actual git repos!)
> **on the other side** (~/lix2n/grainlix2n/grainstore/) - the REFLECTION (grainmirrored copies!)
>
> you can look in the mirror (cursor workspace) and SEE the treasures, but the real treasure chest stays safe in its vault (~/github/)!
>
> **why do we need both?**
> - cursor workspace = only sees ~/lix2n/grainlix2n/
> - external repos = live in ~/github/
> - grainmirror = brings reflections into workspace!
>
> now cursor can read the docs, while you keep the real repos separate for git operations! does this mirror analogy make sense? 🪞⚒️
>
> ready to create your first mirror? 💫"

**glow makes concepts MAGICAL!** ✨

---

## the complete glow-guided setup flow

### here's where it gets really fun!

**after booting glow, you can TALK to glow instead of just reading!** this guide shows you HOW to have those conversations! ⚒️

**the conversational flow**:

1. ✅ boot glow (step 7)
2. 💬 ask glow to help clone repos
3. 💬 ask glow to explain grainmirror
4. 💬 ask glow to guide you through testing
5. 💬 ask glow to help create your first file
6. 💬 ask glow questions about the code
7. 💬 ask glow what to explore next!

**every step is a conversation.** every question gets answered. every concept gets explained with analogies. every victory gets celebrated! 🎉

**this is the FUTURE of technical onboarding!** 🤖⚒️✨

---

## glow's teaching superpowers

### 1. socratic method (questions lead to understanding!)

**glow doesn't**:
> "the algorithm uses permutations to generate codes."

**glow does**:
> "hey, have you ever picked a team where nobody can play twice? that's a permutation! does that connect to grainorder for you? 🎯"

### 2. adaptive pacing (YOUR speed!)

**glow asks**:
> "does this make sense? want me to explain more, or ready to move on? 💭"

**you decide!** need more explanation? glow dives deeper! ready to continue? glow moves forward!

### 3. real-time troubleshooting

**if something breaks**:

> "hmm, steel command not found? no problem! let's troubleshoot together! 🔧
>
> run this command and tell me what you see:
> ```bash
> which steel
> ```
>
> does it show a path, or say 'not found'? 🔍"

**glow debugs WITH you!** 🤖

### 4. celebration culture

**every small win**:

> "🎉 YES! you cloned it! that's your first grain repo! 
>
> **victory dance time!** 💃🕺
>
> ready for the next one? 🔥"

**learning should be FUN!** 🌟

---

## step 10: clone grain repos with glow (NOW using the agent!)

### get the core grain libraries

**grainorder** (permutation file naming):

```bash
cd ~/github/teamtreasure02
git clone https://github.com/teamtreasure02/grainorder.git
```

**graintime** (astronomical timestamps):

```bash
cd ~/github/teamshine05
git clone https://github.com/teamshine05/graintime.git
```

**graincard** (teaching cards):

```bash
cd ~/github/teamrebel10
git clone https://github.com/teamrebel10/graincard.git
```

**grain-steel-stdlib** (community functions):

```bash
cd ~/github/teamtreasure02
git clone https://github.com/teamtreasure02/grain-steel-stdlib.git
```

### verify everything cloned

```bash
ls ~/github/teamtreasure02
ls ~/github/teamshine05
ls ~/github/teamrebel10
```

you should see the repos!

---

## step 7: grainmirror setup (5 minutes)

### what is grainmirroring?

**grainmirroring** = copying files from external repos INTO your monorepo workspace

**why?** so cursor can see everything in one workspace!

### create grainmirror directories

```bash
cd ~/lix2n/grainlix2n/grainstore
mkdir -p teamtreasure02/grainorder
mkdir -p teamshine05/graintime  
mkdir -p teamrebel10/graincard
mkdir -p lix2n/teamlix2ntravel12
```

### copy readmes (manual grainmirror for now!)

```bash
# copy grainorder readme
cp ~/github/teamtreasure02/grainorder/readme.md \
   ~/lix2n/grainlix2n/grainstore/teamtreasure02/grainorder/

# copy graintime readme (when you clone it)
cp ~/github/teamshine05/graintime/readme.md \
   ~/lix2n/grainlix2n/grainstore/teamshine05/graintime/

# copy graincard readme
cp ~/github/teamrebel10/graincard/readme.md \
   ~/lix2n/grainlix2n/grainstore/teamrebel10/graincard/
```

**now cursor can see all readmes** in one workspace! ⚒️

---

## step 8: test grainorder (5 minutes)

### run the tests!

```bash
cd ~/github/teamtreasure02/grainorder
steel grainorder-test.scm
```

**you should see**:
- grainorders generating automatically!
- column-by-column analysis!
- all tests passing! ✅

### generate your first grainorder!

```bash
steel -c '(require "grainorder.scm") (displayln (prev-grainorder "xzvsnm"))'
```

wait, that might not work (steel's -c flag is tricky). let's do it properly:

```bash
cd ~/github/teamtreasure02/grainorder
cat > test-my-first.scm << 'EOF'
(require "grainorder.scm")

(displayln "My first grainorder generation!")
(displayln "")
(displayln "Starting from xzvsnm (max non-archive):")
(displayln (prev-grainorder "xzvsnm"))
(displayln "")
(displayln "One more:")
(displayln (prev-grainorder (prev-grainorder "xzvsnm")))
(displayln "")
(displayln "You just generated grainorders! ⚒️")
EOF

steel test-my-first.scm
rm test-my-first.scm
```

**you just generated your first grainorders!** 🎉

---

## step 9: create your first grain file (5 minutes)

### use grainorder for your own files!

```bash
cd ~/lix2n/grainlix2n/grainstore/lix2n/teamlix2ntravel12

# calculate a grainorder (let's use xzvsjb for your first file!)
# in a real setup, you'd calculate this, but for now:

cat > xzvsjb-12025-10-29--1435-pdt--my-first-grain-lix2n-teamlix2ntravel12.md << 'EOF'
# my first grain file!

**grainorder**: xzvsjb
**timestamp**: 12025-10-29--1435-pdt
**author**: lix2n (that's me!)
**status**: learning grain network! ⚒️

---

## what i learned today

hey, i just set up my grain network environment!

**steps i completed**:
1. ✅ chose my graindevname (lix2n)
2. ✅ installed cursor pro/ultra
3. ✅ set up directory structure
4. ✅ cloned and personalized grainzsh
5. ✅ steel auto-installed!
6. ✅ cloned grain repos
7. ✅ set up grainmirroring
8. ✅ ran grainorder tests
9. ✅ created my first grain file (this one!)

**what's next**:
- explore the steel code
- try modifying grainorder
- create more grain files
- learn graintime
- build something cool!

**feeling**: excited to learn more! 🌊🔥⚒️

---

now == next + 1 🌾
EOF

# verify it exists
ls -la xzvsjb*
```

**you just created your first grain file!** with:
- grainorder (xzvsjb)
- timestamp (1435-pdt)
- proper naming format
- glow g2 voice!

---

## step 10: cursor agent panel setup (2 minutes)

### rename your chat session

in cursor's agent panel (bottom of screen):

1. look for your current chat
2. click the three dots (⋮) next to the chat name
3. select "rename chat"
4. type: `lix2n` (your graindevname!)
5. press enter

**why?** so when you have multiple chats, you know which is which!

### use the agent for grain work

**try asking** (in the agent panel):

```
hey! i just set up grain network. can you help me understand how prev-grainorder works? i read the code but want to understand the carry logic better.
```

**or**:

```
can you help me create a grainorder for a new file? i want to add notes about what i learned today.
```

**the cursor agent knows the grain network codebase!** since you loaded ~/lix2n/grainlix2n/ as your workspace, it can see all the grainmirrored files!

---

## step 11: verify your setup (2 minutes)

### checklist

run these commands to verify everything:

```bash
# 1. check steel
which steel

# 2. check your monorepo
ls ~/lix2n/grainlix2n/grainstore

# 3. check external repos
ls ~/github/teamtreasure02

# 4. check your zshrc
ls -la ~/.zshrc

# 5. check cursor workspace
pwd
```

**all should show your directories correctly!**

### what you should have

```
~/lix2n/grainlix2n/           ← cursor workspace (monorepo!)
~/github/lix2n/                ← your personal repos
~/github/teamtreasure02/       ← grain team repos
~/.zshrc                       ← symlinked to your grainzsh
steel                          ← installed and in PATH!
cursor                         ← running with your workspace!
```

**if any are missing**, go back to that step and troubleshoot!

---

## complete setup commands (copy-paste all at once!)

hey, want to do the ENTIRE setup in one copy-paste? here's everything!

**⚠️ replace `lix2n` with YOUR graindevname throughout!**

```bash
# step 1: create directories
mkdir -p ~/lix2n/grainlix2n/grainstore/lix2n/teamlix2ntravel12
mkdir -p ~/github/lix2n
mkdir -p ~/github/teamtreasure02
mkdir -p ~/github/teamprecision06
mkdir -p ~/github/teamshine05
mkdir -p ~/github/teamrebel10

# step 2: clone grain repos
cd ~/github/teamtreasure02
git clone https://github.com/teamtreasure02/grainorder.git
git clone https://github.com/teamtreasure02/grain-steel-stdlib.git

cd ~/github/teamprecision06
git clone https://github.com/teamprecision06/grainzsh.git

cd ~/github/teamshine05
git clone https://github.com/teamshine05/graintime.git

cd ~/github/teamrebel10
git clone https://github.com/teamrebel10/graincard.git

# step 3: personalize grainzsh
cd ~/github/lix2n
mkdir grainlix2nzsh
cd grainlix2nzsh
cp ~/github/teamprecision06/grainzsh/zshrc .
git init
git checkout -b 12025-10-29--1435-PDT--moon-shravana-asc-capr04-sun-11h--lix2n
git add zshrc
git commit -m '⚒️ initial: personalized grainzsh for lix2n'

# step 4: link zshrc
mv ~/.zshrc ~/.zshrc.backup 2>/dev/null || true
ln -sf ~/github/lix2n/grainlix2nzsh/zshrc ~/.zshrc
source ~/.zshrc

# step 5: grainmirror readmes
cp ~/github/teamtreasure02/grainorder/readme.md \
   ~/lix2n/grainlix2n/grainstore/teamtreasure02/
cp ~/github/teamshine05/graintime/readme.md \
   ~/lix2n/grainlix2n/grainstore/teamshine05/
cp ~/github/teamrebel10/graincard/readme.md \
   ~/lix2n/grainlix2n/grainstore/teamrebel10/

# step 6: test steel!
cd ~/github/teamtreasure02/grainorder
steel grainorder-test.scm

# step 7: open cursor workspace
cd ~/lix2n/grainlix2n
cursor .
```

**that's it!** you're set up! ⚒️

---

## step 12: cursor workspace tour (5 minutes)

### what you'll see in cursor

**sidebar (left)**:
```
grainlix2n/
├── grainstore/
│   ├── teamtreasure02/
│   │   └── readme.md (grainorder docs!)
│   ├── teamshine05/
│   │   └── readme.md (graintime docs!)
│   ├── teamrebel10/
│   │   └── readme.md (graincard docs!)
│   └── lix2n/
│       └── teamlix2ntravel12/
│           └── (your files will go here!)
└── (other files as you create them)
```

**cursor can see**:
- all grainmirrored readmes (learn from them!)
- your personal grainstore (create files here!)
- full grain network documentation

**cursor CANNOT see**:
- ~/github/teamtreasure02/grainorder (external!)
- but you grainmirrored the readme, so you have the docs!

**best of both worlds**: clean workspace + access to documentation! ⚒️

### using cursor agent

**try these prompts**:

```
@grainstore/teamtreasure02/readme.md explain how prev-grainorder works
```

```
help me create a new grain file with the next smallest grainorder
```

```
@grainstore explain the grain network philosophy to me like i'm 10 years old
```

cursor will use the grainmirrored files to answer! 🌟

---

## troubleshooting common issues

### steel not found

**symptom**: `command not found: steel`

**fix**:

```bash
# check if steel built
ls ~/.local/bin/steel

# if not, manually install
cd /tmp
git clone https://github.com/mattwparas/steel
cd steel
cargo build --release
cp target/release/steel ~/.local/bin/
```

### cursor can't find files

**symptom**: cursor says "file not found"

**fix**:
- make sure you opened `~/lix2n/grainlix2n/` (not `~/github/...`)
- cursor workspace = only the monorepo!
- external repos are accessed via grainmirror

### zshrc not loading

**symptom**: changes to zshrc don't appear

**fix**:

```bash
# check the symlink
ls -la ~/.zshrc

# reload manually
source ~/.zshrc

# or restart your terminal
```

---

## what to explore next

### beginner path (first week)

**day 1-2: read the docs**
- start with readme.md in this repo
- read the show hn description (xzvsjk)
- explore steel code philosophy (xzvskd)

**day 3-4: run the code**
- run grainorder tests
- modify a test (change a starting code!)
- see what happens!

**day 5-7: create your own**
- make grain files in your teamlix2ntravel12/
- use grainorder for file naming
- write glow g2 comments!

### intermediate path (first month)

**week 2: understand the algorithm**
- read grainorder.scm line by line
- understand prev-grainorder carry logic
- draw it out on paper!

**week 3: extend it**
- modify grainorder-macros.scm
- add your own helper functions
- contribute to grain-steel-stdlib!

**week 4: build something**
- use grainorder in a real project
- create graintime branches
- generate graincards!

### advanced path (first quarter)

**month 2: contribute**
- port a babashka script to steel
- submit pr to grain repos
- help others learn!

**month 3: explore the vision**
- research urbit integration
- test on redox os (in vm!)
- compile for risc-v

**community building!** 🌍

---

## copy-paste command summary

### quick setup (for experienced users)

**replace ALL instances of `lix2n` with YOUR graindevname!**

```bash
# create structure
mkdir -p ~/lix2n/grainlix2n/grainstore/lix2n/teamlix2ntravel12 ~/github/{lix2n,teamtreasure02,teamprecision06,teamshine05,teamrebel10}

# clone repos
cd ~/github/teamtreasure02 && git clone https://github.com/teamtreasure02/grainorder.git && git clone https://github.com/teamtreasure02/grain-steel-stdlib.git
cd ~/github/teamprecision06 && git clone https://github.com/teamprecision06/grainzsh.git
cd ~/github/teamshine05 && git clone https://github.com/teamshine05/graintime.git
cd ~/github/teamrebel10 && git clone https://github.com/teamrebel10/graincard.git

# personalize grainzsh
cd ~/github/lix2n && mkdir grainlix2nzsh && cd grainlix2nzsh && cp ~/github/teamprecision06/grainzsh/zshrc . && git init && git checkout -b 12025-10-29--1435-PDT--moon-shravana-asc-capr04-sun-11h--lix2n && git add zshrc && git commit -m '⚒️ init: grainzsh for lix2n'

# link zshrc
mv ~/.zshrc ~/.zshrc.backup 2>/dev/null || true
ln -sf ~/github/lix2n/grainlix2nzsh/zshrc ~/.zshrc
source ~/.zshrc

# grainmirror readmes
cp ~/github/teamtreasure02/grainorder/readme.md ~/lix2n/grainlix2n/grainstore/teamtreasure02/
cp ~/github/teamshine05/graintime/readme.md ~/lix2n/grainlix2n/grainstore/teamshine05/
cp ~/github/teamrebel10/graincard/readme.md ~/lix2n/grainlix2n/grainstore/teamrebel10/

# open cursor
cd ~/lix2n/grainlix2n && cursor .
```

**boom! you're set up!** ⚒️🎉

---

## understanding the graindevname pattern

### cvcnc = consonant-vowel-consonant-number-consonant

**why this pattern?**

1. **pronounceable** - the vowels make it speakable!
2. **unique** - number in middle creates variation
3. **bounded** - limited combinations (prevents namespace pollution!)
4. **memorable** - pattern helps you remember
5. **no profanity** - carefully chosen consonants!

**how many possible graindevnames?**

consonants: 19 choices (b,c,d,f,g,h,j,k,l,m,n,p,r,s,t,v,w,x,z)  
vowels: 5 choices (a,e,i,o,u)  
numbers: 10 choices (0-9)

**total**: 19 × 5 × 19 × 10 × 19 = **342,950 possible graindevnames!**

plenty of room for everyone! 🌾

### examples of good graindevnames

- `kae3g` - smooth, easy to say
- `bor7k` - strong sound
- `lix2n` - flows nicely
- `mav5d` - memorable
- `tux9s` - tech vibe

### examples to avoid

- `fuk1t` - sounds like profanity
- `bab3y` - could be awkward
- `dix0k` - potentially offensive

**pick something positive and professional!** ✨

---

## cursor pricing details

### cursor pro ($20/month)

**includes**:
- 500 premium requests/month (gpt-4 / claude-sonnet-3.5)
- unlimited basic completions
- chat with codebase
- cmd-k inline editing
- composer (multi-file editing)

**good for**:
- learning grain network
- personal projects
- occasional development

### cursor ultra ($200/month)

**includes**:
- **unlimited** premium requests! (claude-sonnet-4.5!)
- unlimited basic completions
- everything from pro, but UNLIMITED
- no request counting stress

**good for**:
- heavy development (like this 6-hour session!)
- professional work
- ai pair programming all day

**kae3g uses**: cursor ultra (enabled this entire session!)

### free trial

cursor offers free trial! try it before committing!

**sign up**: https://cursor.com/pricing

---

## repository structure explained

### the monorepo pattern (cursor workspace)

```
~/lix2n/grainlix2n/              ← YOUR CURSOR WORKSPACE
└── grainstore/                   ← all grain files
    ├── lix2n/                    ← YOUR personal namespace
    │   └── teamlix2ntravel12/    ← your travel/journal repo
    ├── teamtreasure02/           ← grainmirrored from teams
    ├── teamshine05/
    └── teamrebel10/
```

**cursor sees**: everything in grainlix2n/

### the external repos pattern

```
~/github/                         ← EXTERNAL (cursor doesn't see)
├── lix2n/                        ← YOUR repos
│   └── grainlix2nzsh/            ← your personalized zsh
├── teamtreasure02/               ← team repos (org/template)
│   ├── grainorder/
│   └── grain-steel-stdlib/
├── teamprecision06/
│   └── grainzsh/
└── (other teams...)
```

**cursor doesn't see**: ~/github/...  
**but you grainmirrored the important files!**

### why this separation?

**benefits**:
- cursor workspace stays clean (only your monorepo)
- external repos are full git repos (push/pull normally)
- grainmirror brings docs into workspace
- best of both worlds! ⚒️

---

## ubuntu repository structure (for ubuntu users!)

### if you're on ubuntu 24.04 lts (like kae3g!)

**additional setup for system integration**:

```bash
# add grain bins to system path (if you want!)
sudo mkdir -p /opt/grain
sudo ln -s ~/github/teamtreasure02/grainorder /opt/grain/grainorder
sudo ln -s ~/github/teamtreasure02/grain-steel-stdlib /opt/grain/stdlib

# add to system PATH (optional!)
echo 'export PATH="/opt/grain/grainorder:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

**benefits**:
- system-wide access to grain tools
- feels like native ubuntu packages
- professional setup!

**but not required!** local ~/github setup works great!

---

## questions you might have

### "do i need to know rust?"

**nope!** steel code looks like scheme (lisp). you don't touch rust at all!

**example steel code**:
```steel
(define (greet name)
  (string-append "hello, " name "!"))
```

if you know ANY lisp (scheme, clojure, racket), you'll feel at home!

### "do i need to know scheme?"

**helpful but not required!**

**scheme basics** (15 min to learn!):
- functions: `(define (name args) body)`
- if: `(if condition then else)`
- let: `(let ([x 10]) (+ x 5))`
- lists: `'(1 2 3 4)`

**that's 80% of what you need!** the rest you learn by reading our glow g2 comments! 📚

### "how much does this cost?"

**software: all free!**
- steel: free, open source
- grain network: free, open source  
- all repos: free, open source
- ubuntu: free!

**only cost: cursor subscription**
- pro: $20/month
- ultra: $200/month
- (or use free tier with limits!)

### "how long to get productive?"

**day 1**: setup complete (30 min with this guide!)  
**day 2-3**: understand grainorder (reading + testing)  
**week 1**: creating your own grain files  
**week 2**: modifying steel code  
**month 1**: contributing to grain network!

**learning curve is GENTLE** thanks to glow g2 teaching! 🌱

### "can i use this for my projects?"

**YES! absolutely!**

grainorder is:
- production-ready
- comprehensively tested
- open source
- yours to use!

**use it for**:
- documentation sites
- blog posts
- project files
- database ids
- anything that needs chronological ordering!

---

## links to resources

### grain network repos

**grainorder** (permutation file naming):
- https://github.com/teamtreasure02/grainorder

**graintime** (astronomical timestamps):
- https://github.com/teamshine05/graintime

**graincard** (teaching cards):
- https://github.com/teamrebel10/graincard

**grainzsh** (shell config):
- https://github.com/teamprecision06/grainzsh

**grain-steel-stdlib** (community functions):
- https://github.com/teamtreasure02/grain-steel-stdlib

### external tools

**steel language**:
- https://github.com/mattwparas/steel
- rust-hosted scheme!

**cursor editor**:
- https://cursor.com
- ai pair programming!

### kae3g's repos (examples!)

**travel log** (session docs, examples):
- https://github.com/kae3g/teamkae3gtravel12

**monorepo** (full setup):
- https://github.com/kae3g/grainkae3g

---

## after setup: your first grain session!

### what to do in your first hour

**1. explore the codebase** (15 min)

```bash
cd ~/github/teamtreasure02/grainorder
cat grainorder.scm | head -50
cat grainorder-macros.scm | head -50
```

read the comments! they teach! 📚

**2. run the tests** (5 min)

```bash
steel grainorder-test.scm
```

watch grainorders generate! ⚒️

**3. create your first grain** (10 min)

```bash
cd ~/lix2n/grainlix2n/grainstore/lix2n/teamlix2ntravel12
cat > xzvsjb-12025-10-29--1435-pdt--my-notes-lix2n-teamlix2ntravel12.md << 'EOF'
# my grain network notes

**grainorder**: xzvsjb
**author**: lix2n
**status**: learning! ⚒️

## what i explored today

(write your notes here!)

now == next + 1 🌾
EOF
```

**4. ask cursor questions** (30 min)

use the agent panel to ask about:
- how does prev-grainorder work?
- what's a good next grainorder for my file?
- explain reversed indexing to me
- how do i contribute to grain network?

**cursor + grain network = powerful learning!** 🌊🔥

---

## welcome to grain network! 🌾⚒️

you're now set up with:
- ✅ cursor (ai pair programming!)
- ✅ graindevname (your unique identity!)
- ✅ directory structure (monorepo + external!)
- ✅ grainzsh (auto-installs steel!)
- ✅ steel (rust-hosted scheme!)
- ✅ grain repos (grainorder, graintime, etc!)
- ✅ grainmirror (docs in workspace!)
- ✅ first grain file created!

**what you can do now**:
- generate grainorders ⚒️
- create grain files 📝
- explore steel code 🔍
- ask cursor questions 💬
- contribute to community 🌍
- build toward sovereignty! 🏔️

**the journey begins!** each grain leads to the next grain. each step teaches something new. each file adds to the harvest.

now == next + 1 🌾

welcome aboard! 🌊🔥⚒️✨

---

now == next + 1 🌾

**grainorder**: xzvshn (getting started guide!)  
**timestamp**: 12025-10-29--1435-pdt  
**format**: copy-paste ready commands, step-by-step, zero-to-hero!  
**voice**: glow g2 (patient guide helping you succeed!)  
**status**: complete setup guide, ready for new grain developers! ⚒️

_this guide takes you from "what is grain network?" to "i just generated my first grainorder!" in 30 minutes. every command is copy-pasteable. every step is explained. welcome to the grain network family!_ 🌾⚒️✨

