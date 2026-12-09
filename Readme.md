# LINUX   
---   
   
# Table of content: 

- [LINUX](#linux)
- [Table of content:](#table-of-content)
- [Work with bash](#work-with-bash)
  - [Installation](#installation)
  - [Basics](#basics)
    - [What to do with commands](#what-to-do-with-commands)
    - [Good to know](#good-to-know)
  - [More Rights](#more-rights)
  - [Find help - Manual Pages](#find-help---manual-pages)
    - [man](#man)
    - [info](#info)
    - [docs](#docs)
    - [tldr](#tldr)
    - [gnome-help](#gnome-help)
  - [Alias - Redefining and Renaming Commands](#alias---redefining-and-renaming-commands)
  - [Reboot tut gut](#reboot-tut-gut)
  - [Directory of Output or Input](#directory-of-output-or-input)
  - [Navigating through Directory](#navigating-through-directory)
  - [Managing Directories](#managing-directories)
  - [Find Files and Directories](#find-files-and-directories)
  - [Special Linux Directories](#special-linux-directories)
  - [Reading a file](#reading-a-file)
  - [Comparing files](#comparing-files)
  - [Patching files](#patching-files)
  - [Links to files](#links-to-files)
  - [Editors](#editors)
    - [Nano](#nano)
    - [VIM](#vim)
      - [Modes:](#modes)
      - [Commands:](#commands)
      - [How to use:](#how-to-use)
    - [emacs](#emacs)
  - [Creating executable files](#creating-executable-files)
      - [Create file first (best practice: .sh)](#create-file-first-best-practice-sh)
      - [Variables](#variables)
      - [parameters](#parameters)
      - [if-statement](#if-statement)
      - [case](#case)
      - [loops](#loops)
      - [interaction](#interaction)
- [Configure the system](#configure-the-system)
  - [Package Manager APT / DPKG](#package-manager-apt--dpkg)
  - [Package Manager RPM / DNF](#package-manager-rpm--dnf)
    - [Useful](#useful)
    - [Install packages](#install-packages)
    - [Remove packages](#remove-packages)
    - [Search and find packages](#search-and-find-packages)
    - [Information about packages](#information-about-packages)
    - [Verification](#verification)
    - [Updates](#updates)
    - [Repositories](#repositories)
    - [Other repositories](#other-repositories)
    - [Special](#special)
    - [Red Hat Errata](#red-hat-errata)
  - [Package Manager Flatpak](#package-manager-flatpak)
    - [Basics](#basics-1)
    - [Installation](#installation-1)
    - [Repositories](#repositories-1)
  - [Create Debian-Packages](#create-debian-packages)
  - [Managing Processes](#managing-processes)
  - [Background Jobs](#background-jobs)
  - [TuneD](#tuned)
    - [Profiles](#profiles)
    - [Own Profiles](#own-profiles)
  - [Booting the system and GRUB](#booting-the-system-and-grub)
    - [Configurations](#configurations)
    - [Targets](#targets)
    - [Reset Root-Password without permissions](#reset-root-password-without-permissions)
  - [Templating Images](#templating-images)
    - [Bootc](#bootc)
  - [Swap](#swap)
  - [Logging (Journalctl, ausearch)](#logging-journalctl-ausearch)
    - [journalctl](#journalctl)
    - [ausearch](#ausearch)
    - [logger](#logger)
- [For more efficiency](#for-more-efficiency)
  - [Automated Jobs](#automated-jobs)
    - [Cron](#cron)
    - [At](#at)
    - [Sleep](#sleep)
  - [Systemd-Units](#systemd-units)
  - [Synchronize Directories](#synchronize-directories)
  - [Compressing](#compressing)
    - [gzip](#gzip)
    - [bzip2](#bzip2)
    - [xz](#xz)
    - [zip](#zip)
    - [tar](#tar)
- [Administration](#administration)
  - [Users](#users)
  - [Managing Users](#managing-users)
  - [Group Users](#group-users)
  - [Permissions](#permissions)
    - [Finding Permission](#finding-permission)
    - [Access Control Lists (ACL)](#access-control-lists-acl)
    - [sudo](#sudo)
  - [Network settings](#network-settings)
    - [iptables](#iptables)
    - [nftables](#nftables)
    - [Interfaces](#interfaces)
    - [NetworkManager](#networkmanager)
    - [DNS](#dns)
    - [Network Name Spaces](#network-name-spaces)
    - [Ports](#ports)
    - [Ping](#ping)
    - [LLDP (lldpd)](#lldp-lldpd)
  - [Firewall (Firewalld)](#firewall-firewalld)
    - [Concept](#concept)
    - [General](#general)
    - [Show Information](#show-information)
    - [Managing](#managing)
    - [Rich Language](#rich-language)
    - [Port forwarding](#port-forwarding)
  - [Remote Control (SSH, transfering files)](#remote-control-ssh-transfering-files)
    - [Connection - The Basics](#connection---the-basics)
    - [Configure SSH-keys](#configure-ssh-keys)
    - [Tips](#tips)
    - [SCP](#scp)
    - [SFTP](#sftp)
  - [Administration settings](#administration-settings)
    - [Change Hostname](#change-hostname)
    - [Change time](#change-time)
    - [Time Convertion](#time-convertion)
    - [NTP server](#ntp-server)
  - [Managing Storage](#managing-storage)
    - [Basics](#basics-2)
    - [Mounting](#mounting)
    - [fstab](#fstab)
    - [Directory Information (Mounting)](#directory-information-mounting)
    - [autofs](#autofs)
    - [File Systems](#file-systems)
    - [Creating partitions](#creating-partitions)
    - [Network File Share (NFS)](#network-file-share-nfs)
- [Advanced Section](#advanced-section)
  - [Logical Volume Group (LVM)](#logical-volume-group-lvm)
    - [Show Informations](#show-informations)
    - [Creation](#creation)
    - [Extending Storage](#extending-storage)
    - [Shrink Storage](#shrink-storage)
    - [Removing a device](#removing-a-device)
    - [Removing / Deleting](#removing--deleting)
  - [SELinux](#selinux)
    - [Contexts](#contexts)
    - [Booleans](#booleans)
    - [Ports](#ports-1)
  - [Containerisation (Podman / Docker)](#containerisation-podman--docker)
    - [Concept](#concept-1)
    - [Docker](#docker)
    - [Images](#images)
    - [Login and more images](#login-and-more-images)
    - [Own Images](#own-images)
    - [Show information](#show-information-1)
    - [Create containers](#create-containers)
    - [Managing containers](#managing-containers)
    - [Ports](#ports-2)
    - [Environment Variables](#environment-variables)
    - [Quadlets / Automation with Systemd](#quadlets--automation-with-systemd)
    - [More Automation](#more-automation)
- [Additional Topics](#additional-topics)
  - [Curl](#curl)
  - [Git](#git)
    - [Configuration](#configuration)
    - [Create Repository](#create-repository)
    - [Commit](#commit)
    - [Branches](#branches)
    - [Merging](#merging)
  - [HTTP-Server](#http-server)
    - [Simple Setup](#simple-setup)
    - [Configuration](#configuration-1)
    - [Security configuration](#security-configuration)
    - [SSL-Certificat and Certbot](#ssl-certificat-and-certbot)
  - [Cloud-Init](#cloud-init)
  - [Red Hat specific](#red-hat-specific)
    - [Registration](#registration)
    - [Vulnerability Management](#vulnerability-management)
    - [Red Hat Cockpit](#red-hat-cockpit)
    - [Command Line Assistant](#command-line-assistant)
 
--- 
---  

# Work with bash
   
## Installation   
   
Choosing right distribution: [distrowatch.com](www.distrowatch.com) , [distrochooser.de](https://distrochooser.de/de)   
e.g. Ubuntu, Debian, Mint, Fedora, Red Hat Enterprise Linux (RHEL), Arch, openSUSE, NixOS, Kali Linux, ...   
   
Most have Live-Versions: Testing out without installing   
[Ubuntu Documentation](https://documentation.ubuntu.com/desktop/en/latest/tutorial/try-ubuntu-desktop/)   
   
--\> flash USB with ISO --\> Boot from USB --\> Test Distro --\> Remove or Installing from Live Version   
(Dual Boot with Windows possible)   
   
> [!NOTE] Information:
> If you have VM, Raspberry, ... and you want to get access from remote --> use SSH   
--\> `ssh <username>@<ip>`   
--\> for more information: Section Remote Control   
   
## Basics   
   
### What to do with commands   
   
```echo``` ... print text to console   
   
``Ctl+L`` ... clear screen   
``clear`` ... clear screen   
   
``history`` ... show last commands   
``histroy !-<number>`` ... executes command on place <number> in history list   
   
``<cmd1> && <cmd2>`` ... connects to commands. e.g.   
``<apt update> && apt upgrade  `` --\> second will only run, when 1 is succesfully terminated   
   
``<command1>; <command2> `` ... first command 1, then command2   
   
``!!`` ... previous command   
--\> ``!! --now`` ... last command with additional argument   
   
``^<word1>^<word2>`` ... run previous command, but replace word1 wird word2   
   
### Good to know   
   
dmesg --\> show kernel messages   
   
``echo \$?`` ... prints out exit code from previous executation   
--\> "``0``" --\> correct   
--\> "``127``" --\> error code   
   
Tabcompletion, when next word is unique   
Double Tab to see all possible options   
   
Hidden files starts with an ``.``   
   
``exit`` ... ending a session (e.g. ssh, su)   
   
## More Rights   
   
``su -`` ... substitute user ("everything"), login as root   
``su`` ... same   
   
``sudo <command>`` ... superuser do, execute as root, but its audited (best practise)   
``sudo -i`` ... creats subshell, every following command is executed as root   
   
--\> more information: [Permissions](#permissions)   
   
## Find help - Manual Pages   
   
### man   
   
divided in topics   
   
a given topic may have multiple pages associated with it    
default order determining which one is displayed when no options or section number is specified   
sections:    
   
1. User commands (both executable and shell programs)   
2. System calls (kernel routines invoked from user space)   
3. Library functions (provided by program libraries)   
4. Special files (such as device files)   
5. File formats (for many configuration files and structure)   
6. Games (bit historical)   
7. Conventions, standards, and miscellaneous (protocols, file systems)   
8. System administration and privileged commands (maintanance tasks)   
9. Linux kernel API   
   
``man <package>`` ... show discription and Manual Page   
   
``man -f <package>`` ... to list all pages on the topic; generates the same result as typing whatis <package>   
``man -k <package>`` ... shows all they have <name> in their description; generates the same result as typing    apropos <package>
``man --regex <regular expression>`` ... searching with regular expression * ? ...   
   
``man 7 <package>`` ... specific chapter (e.g. 7)   
``man -a <package>`` ... all but in order one by another like a book   
   
``/`` ... search in man page   
``Enter`` ... jump to next finding   
   
### info   
   
find information through manuals   
   
``info <package>``   
``-a`` ... use all mathing manuals   
   
> [!NOTE] Information:
> more options with emacs   
   
### docs   
   
find huge documentation: ``/usr/share/doc ``  
   
### tldr   
   
not pre-installed (--\> Package Management)   
   
``tldr <package>`` ... show discription and most common commands/use cases   
   
### gnome-help   
   
``yelp``   
   
## Alias - Redefining and Renaming Commands   
   
``alias <name>=<cmd>`` ... redefine new command   
``unalias`` ... undefine this command   
``alias`` ... show aliases   
   
> [!NOTE] Information:
> 
> To make the alias persistent, just place it in your ``$HOME/.bashrc file``.   
   
## Reboot tut gut   
   
``reboot``   
``poweroff``   
   
``shutdown <time> <message>`` ... time and printed warning optional   
``shutdown <hh>--\><mm>`` ... shutdown in hh hours and mm minutes   
``shutdown +<minutes>`` ... shutdown in <minutes>   
``shutdown now ``  
   
## Directory of Output or Input   
   
``|`` ... Output is input of another   
   
``do_something < input-file``   
``do_something > output-file``   
``do_something < input-file > output-file``   
``>`` ... redirect into   
``>>`` ... append   
   
A special shorthand notation can send anything written to file descriptor 2 (stderr) to the same place as file    descriptor 1 (stdout): ``2>&1``.
   
``do_something > all-output-file 2>&1   ``
   
``do_something >& all-output-file`` ... easier syntax for the above   
   
``do_something 2> error-file`` ... 2 because of error-code layers   
   
## Navigating through Directory   
   
``which`` ... shows path of an executable file   
``wheris`` ... shows path, is more powerful   
   
``pwd`` ...	Displays the present working directory   
``cd`` ...	Change to your home directory; shortcut name is ~ (cd ~)   
``cd ..``	... Change to parent directory (..)   
``cd -`` ... Change to previous working directory; - (minus)   
``.`` ... present directory   
   
``pushd /tmp`` ... changes dir and put it on stack, "forward", without argument is switches top two elements   
``popd`` ...  removes the top directory from the stack, and changes to the new top directory   
--\> add to stack only with pushd   
``dirs`` ... show stack   
   
``ls`` ... shows directory below current dir, can filter e.g. ls *file*   
``-a`` ... lists all, hidden files additionally   
``-l`` ... lists information   
``-h`` ... human readable   
   
``tree`` ... shows directory-tree   
``-d`` ... only directories   
   
``df -h`` ... filesystems (in human readable)   
   
``lsblk`` ... show partitioning and drives   
   
## Managing Directories   
   
``touch`` ... is used to set the access, change, and edit times of files, as well as to create empty files.   
   
``mkdir <path>``   
``-p`` ... create all missing subdirectories, when missing   
``rmdir <path>`` ... delete   
``rm -rf <path>`` ... remove it with everything in it   
``rm -i`` ... remove with confirmation   
   
``cp`` ... copy   
   
``mv <old> <new>`` ... Move a file to another location, while possibly changing its name at the same time   
--\> simply rename a file/dir   
   
``dd`` ... for copy and convert   
   
``du -sh`` ... estimate file space usage, summerized human readable   
   
## Find Files and Directories   
   
``locate`` ... find files   
--\> probably "``update updatedb``" after change for refreshing the db   
   
``find`` ... recursive search   
``-name`` ... only list files with a certain pattern in their name   
``-iname`` ... ignore the case of file names   
`-type` ... which will restrict the results to files of a certain specified type   
`-d` ... for directory   
`-l` ... for symbolic link   
`-f` ... for a regular file   
`-exec` ... run command on files they match the search criteria   
`-ok` ... ask for permission before execution   
`-size <operation><number>` ... +n -> greater than n; - -> less than n; n -> exact n   
--\> much more possibilities   
   
`find -name "*.swp" -exec rm {} ';'` ... To find and remove all files that end with .swp   
   
`{}` ... placeholder that will be filled with all the file names that result from the find expression, and the    preceding command will be run on each one individually
   
to end the command with either '``;``' (including the single-quotes) or ``\;``   
   
## Special Linux Directories   
   
`/` ... root-dir   
   
`/root` ... home of root-user   
`/home` ... personal files   
`/bin` ... Binairies requiered by all   
`/sbin` ... Binairies esential for system; important commands for system administration   
`/usr/bin` ... not essential --\> but obsolete   
`/dev` ... mounted devices   
`/var` ... variable entries like log files, lib, print queries, temps, network things too... (big data won't destroy sys)  
`/etc` ... sys config files (not user-specific, they are under /usr)   
`/boot` ... for starting sys; for bootloader   
`/lib` sometimes additionally `/lib64` ... common code shared by apps and needet to run (kernel modules under ``/lib/modules/<kernel-version-number>``)
`/run/media/usr/<name>` ... temporarily mouted file sys (historically under ``/media``)   
`/mnt` ... same, but more nfs, normally not mounted or temporarilly partitions like loopback fs    
`/opt` ... Optional application software packages   
`/sys` ... Virtual pseudo-filesystem giving information about the system and the hardware; can used to alter system parameters and for debugging
`/srv` ... Site-specific data served up by the system   
`/tmp` ... Temporary files; on some distributions erased across a reboot and/or may actually be a ramdisk in memory   
`/usr` ... Multi-user applications, utilities and data   
`/run` ... for programms, when they have to temporarily store important information; regenerated after every reboot   
   
> [!NOTE] Information:
> mounting other devices, ... --\> Managing Storage   
   
## Reading a file   
   
`*` ... everything   
`?` ... matches any character   
`[set]`	... matches any character in the set of characters, for example ``[adf]`` will match any occurrence of a, d, or f   
`[!set]` ... matches any character not in the set of characters   
   
`grep <option> <what I'm searching for> <file>` ... print lines that match patterns; pattern can be in ``""``   
`-r <dir>` ... recursively from starting dir + which file (without dir: current location)   
`-i` ... case-sensitive   
`-C<number>` ... (e.g. ``-C1`` lines before and after)   
`-A` ... context after   
`-B` ... context before   
`-c` ... count matches   
   
`cat` ... type out a file (or combine files)   
`tac` ...	look at a file backwards, starting with the last line   
``-n`` with lines   
`head` ... show the first few lines of a file   
`tail` ... show the last few lines of a file   
``-n`` last n lines     
`less` ... scrollable   
   
## Comparing files   
   
`diff <option> <files>` ... compare file line by line   
`-c` ... Provides a listing of differences that include three lines of context before and after the lines differing in content   
`-r` ... Used to recursively compare subdirectories, as well as the current directory   
`-i` ... Ignore the case of letters   
`-w` ... Ignore differences in spaces and tabs (white space)   
`-q` ... Be quiet--\> only report if files are different without listing the differences   
--\> more on man-pages   
   
`cmp` ... for binairies   
`diffuse, vimdiff, and meld` ... graphical   
   
## Patching files   
   
``diff -original newfile > patchfile``  
``patch -p1 < patchfile``   
`patch <originalfile> <patchfile>` ... first more common because recursive   
   
`file <name>` ... tests file-type   
   
## Links to files   
   
`ln <file1> <file2>` ... suppose that file1 already exists. "copy" of file   
   
`ln -s <file1> <file3>` ... softlink: pointer   
   
## Editors   
   
### Nano   
   
``nano <file/filedirectory>``   
   
### VIM   
   
``vim <file/filedirectory> ``  
`vi -r myfile` ... Start and edit myfile in recovery mode from a system crash   
   
#### Modes:   
- Command (Default)   
- Insert (typing i; for writing)   
- Line (Type --\> to Line editing commands)   
- `vimtutor` ... tutorial   
   
#### Commands:   
`:r <file2>` ... Read in file2 and insert at current position   
`:w` ... Write to the file   
`:w <file>` ... Write out to myfile   
`:w! <file2>` ... Overwrite file2   
`:x or :wq` ...Exit and write out modified file   
`:q` ... Quit   
`:q!` ... Quit even though modifications have not been saved   
   
#### How to use:   
`arrow keys` ... To move up, down, left and right   
`j or <ret>` ... To move one line down   
`k` ... To move one line up   
`h or Backspace` ... To move one character left   
`l or Space` ... To move one character right   
`0` ... To move to beginning of line   
`\$` ... To move to end of line   
`w` ... To move to beginning of next word   
`:0 or 1G` ... To move to beginning of file   
`:n or nG` ... To move to line n   
`:\$ or G` ... To move to last line in file   
`CTRL-F or Page Down` ... To move forward one page   
`CTRL-B or Page Up` ... To move backward one page   
`^l` ... To refresh and center screen   
   
`/<pattern>` ... Search forward for pattern   
`?<pattern>` ... Search backward for pattern   
`n` ... Move to next occurrence of search pattern   
`N` ... Move to previous occurrence of search pattern   
   
`a` ... Append text after cursor; stop upon Escape key   
`A` ... Append text at end of current line; stop upon Escape key   
`i` ... Insert text before cursor; stop upon Escape key   
`I` ... Insert text at beginning of current line; stop upon Escape key   
`o` ... Start a new line below current line, insert text there; stop upon Escape key   
`O` ... Start a new line above current line, insert text there; stop upon Escape key   
`r` ... Replace character at current position   
`R` ... Replace text starting with current position; stop upon Escape key   
`x` ... Delete character at current position   
`<N>x` ... Delete N characters, starting at current position   
`dw` ... Delete the word at the current position   
`D` ... Delete the rest of the current line   
`dd` ... Delete the current line   
`<N>dd or d<N>d` ... Delete N lines   
`u` ... Undo the previous operation   
`yy` ... Yank (copy) the current line and put it in buffer   
`<N>yy or y<N>y` ... Yank (copy) N lines and put it in buffer   
`p` ... Paste at the current position the yanked line or lines from the buffer   
`sh`  ... opens an external command shell   
`!` ... command within vi (non-interactive)   
`! wc %` ... counting words of current textfile (the %)   
   
In Command-mode:   
`<number>i<word>` ... Write <word> <number>-times   
`f/F<word> find word (number before: third/fourth/`...)   
   
### emacs   
   
`emacs myfile` ... Start emacs and edit myfile   
`CTRL-x i` ... Insert prompted for file at current position   
`CTRL-x s` ... Save all files   
`CTRL-x CTRL-w` ... Write to the file giving a new name when prompted   
`CTRL-x CTRL-s` ... Saves the current file   
`CTRL-x CTRL-c` ... Exit after being prompted to save any modified files   
`arrow keys` ... Use the arrow keys for up, down, left and right   
`CTRL-n` ... One line down   
`CTRL-p` ... One line up   
`CTRL-f` ... One character forward/right   
`CTRL-b` ... One character back/left   
`CTRL-a` ... Move to beginning of line   
`CTRL-e` ... Move to end of line   
`Meta-f` ... Move to beginning of next word   
`Meta-b` ... Move back to beginning of preceding word   
`Meta-<` ... Move to beginning of file   
`Meta-g-g-n` ... Move to line n (can also use 'Esc-x Goto-line n')   
`Meta->` ... Move to end of file   
`CTRL-v or Page Down` ... Move forward one page   
`Meta-v or Page Up` ... Move backward one page   
`CTRL-l` ... Refresh and center screen   
   
`CTRL-s` ... Search forward for prompted pattern, or for next pattern   
`CTRL-r` ... Search backwards for prompted pattern, or for next pattern   
   
`CTRL-o` ... Insert a blank line   
`CTRL-d` ... Delete character at current position   
`CTRL-k` ... Delete the rest of the current line   
`CTRL-_` ... Undo the previous operation   
`CTRL- (space or CTRL-@)` ... Mark the beginning of the selected region (the end will be at the cursor position)   
`CTRL-w` ... Delete the current marked text and write it to the buffer   
`CTRL-y` ... Insert at current cursor location whatever was most recently deleted   
   
``Ctrl-H`` and then ``t`` Tutorial   
   
## Creating executable files   
   
#### Create file first (best practice: .sh)   
   
write   
`#!/bin/bash` ... on first line (link to executable commands in system)   
   
and then make it executable:   
`chmod +x test.sh` ... giving permissions to execute   
   
``#comment``   
   
#### Variables   
```
var='Hello World'   
anothervar=$var                 #! no Spaces between =   
varb=$var' connect'             #--\> varb='Hello World connect'     
```

```
varcommand=$(command)           #output saved in variable   
```

```
function   
function fkt {   
echo "hi"   
}   
fkt  
``` 
   
#### parameters   
   
`\$1 \$2 \$3 [...]` ... call parameters   
   
`\$0` ... call name of script   
   
`\$@` ... all parameters   
   
`\$#` ... call the count of all parameters   
   
`args=("\$@")` ... save parameters in an array   
   
`echo \${args[0]} \${args[1]} \${args[2]}` ... call values in array   
   
#### if-statement   
   
--\> see more on man test   
   
``!`` ... negation   
``-eq / =`` ... equal   
``!= / -ne`` ... not equal   
``-ge`` ... greater than or equal   
``-gt`` ... greater than   
``-le`` ... less than or equal   
``-lt`` ... less than   
  
``-a `` ... and   
``-o `` ... or   

Example:  
```   
if test \$var -ne 2; then   
echo "Hello"   
elif [ condition ]; then   
else   
echo "Hi"   
fi 
```  
   
Alternative:
```   
if [ \$var -ne 2 ]; then         #!the spaces are nescessary!!!   
echo "Hello"   
else   
echo "Hi"   
fi                              #to finish the if-statement   
```

#### case   

``` 
case \$ANSWER in   
   
  (y | Y | yes | Yes | YES)   
    `echo "Continuing`..."   
    ;;   
   
  (n | N | no | No | NO)   
    echo "Aborted."   
    exit 1   
    ;;   
   
  (*)   
    echo "Invalid input. Please enter y or n."   
    exit 1   
    ;;   
esac                            #to finish the case   
```

#### loops   

For-Loop:
``` 
for f in $( ls /etc/ ); do   
echo $f   
done   
``` 

UUntil-Loop:
```
counter=0   
until [ $counter -gt 10 ]; do   
echo "Der Wert ist: $counter"   
let counter=counter+1   
done   
```

While-Loop:
```
while [ "$x" != "0" ] do    
echo "Ergebnis: $ergebnis"   
done   
```

#### interaction   

```   
read -p "Please write two integers: " x y   
ergebnis=$(( x * y ))   
echo ergebnis   
```

# Configure the system

## Package Manager APT / DPKG   
   
for Debian, Ubuntu, Mint, ...   
   
`apt install <package>` ... with dependencies   
`dpkg --install <package.deb>` ... without dependencies   
`apt install <Paket-Name-1> <Paket-Name-2>` ... \<paketname-n\>   
`apt install <Paket-Name>=<Version>` ... specific version   
``apt-get install <package>``   
``apt reinstall <Paket-Name>``   
``apt-get remove <package>``   
`dpkg --remove foo.deb` ... package without dependencies   
`apt-get --purge remove <paketname>` ... removes a package and the configuration files   
`apt autoremove` ... not used packages will be deleted, e.g. broken dependencies   
`apt purge <Paket-Name>` ... clean package / correct broken files   
`apt update <package>` ... serch for updates, special package optional   
`apt upgrade` ... install updates   
`apt update && apt upgrade -y` ... combines and confirms automatically   
`apt dist-upgrade` ... hole system upgrade   
`dpkg --install foo.deb` ... updates special package without dependencies   
`apt search <search-text>` ... searching for packages   
``apt show <package-name>``   
`dpkg --listfiles foo` ... shows information about package   
``apt list --installed ``  
``dpkg --list``    
``apt list --upgradable``   
``apt-cache search <package>``   
`dpkg --search file` ... What package is file part of?   
`apt depends <package-name>` ... show dependencies   
``apt help``   
   
Apt and Apt-get not really different   
   
## Package Manager RPM / DNF   
   
for Red Hat Enterprise Linux, Fedora, CentOS, AlmaLinux, openSUSE ...   
   
### Useful   
   
`dnf history` ... show changes/last commands   
`dnf -y history rollback <ID-number>` ... change back to state, after ID \<number>   
   
``dnf needs-restating -r ``  
   
### Install packages   
   
`dnf install <package>` ... with dependencies, also already donloaded   
``dnf -y install <package>``   
   
``dnf reinstall <package>``   
   
`rpm -i <package>.rpm` ... without dependencies   
   
### Remove packages   
   
`dnf remove <package>` ... with dependencies   
``dnf -y remove <package>``   
`rpm -e <package.rpm>` ... without dependencies   
   
### Search and find packages   
   
`dnf list` ... list all installed packages   
`rpm -qa` ... same   
`dnf list "<package>"` ... installed version   
   
``dnf search <package>``   
   
`dnf provides <command>` ... which packages includes this command?   
`rpm -qf <file>` ... What package is file part of?   
`rpm -ql <packages>` ... list files which from this package   
   
### Information about packages   
   
`rpm -qil <package>` ... information about package   
`rpm -q --scripts <package>` ... shows installation script   
`rpm -q --changelog <package>` ... shows changelog   
   
### Verification   
   
`rpm -V <package>` ... (verify) check package against expected files; attributes:   
`-S` ... file Size differs   
`-M` ... Mode differs (includes permissions and file type)   
`-5` ... digest (formerly MD5 sum) differs   
`-D` ... Device major/minor number mismatch   
`-L` ... readLink path mismatch   
`-U` ... User ownership differs   
`-G` ... Group ownership differs   
`-T` ... mTime differs   
`-P` ... caPabilities differ   
   
### Updates   
   
`dnf list updates` ... show updates   
`dnf updateinfo list` ... show update information and errata   
`dnf updateinfo info <concrete errata>` ... show update infos and concrete information and cve   
`dnf update <package>` ... update packages, special package optional   
`rpm -U <package>.rpm` ... updates special package without dependencies   
`dnf update --security` ... only security fixes   
`dnf update --sec-severity=Important --sec-severity=Critical` ... highest priority   
   
### Repositories   
   
`dnf repolist` ... show enabled repositories   
`-v` ... show more information   
`--all` ... show all repositories   
`--enabled <repo>` ... enable repository (there are 100000 other ways to enable repos, don't be confused)   
`--disable <repo>` ... disable repository   
   
> [!NOTE] Information:
> highest version wins when more than one package with same name or lowest priority (see next subsection)   
   
### Other repositories   
   
`dnf config-manager` ... general command   
`--add-repo <file or url>` ... add and enable repository   
   
manually:   
   
1. Mount repo, e.g. repo from ISO --\> Mount DVD-drive   
   
2. file in ``/etc/yum.repos.d/*.repo``   
   
3. per Repository following section   
```   
[<Repo-ID, no spaces>]   
name=<name (would be shown)>   
baseurl=file://<mountpoint and path to repo>   
priority=99   
enabled=1   
gpgcheck=0   
gpkey=<path, where key is located>   
```   
   
`Priority` ... optional, lowest wins, default 99; for packages, when more than one package with same name, repo with lowest prio wins   
`<Repo-ID>` ... has to be unique, for identification   
`baseurl` ... URL possible too, e.g. https://example.com/...   
`gpkey` ... for experiments okay, when optional; only when gpcheck=1, (e.g. in ISO, key is located there)   
   
4. enable repo   
   
> [!NOTE] Information:
> take care about the "``/``" in baseurl, e.g. ``=file:///mnt/iso/repo``   
   
### Special   
   
`dnf download <package, url or file>` ... download a package into current dir   
`--downloaddir` ... download a package into given dir   
`--resolve` ... check already installed dependencies and download not installed too   
`--alldeps` ... download all dependencies, regardless of already existing packages   
   
### Red Hat Errata   
   
Red Hat Bug Advisory (RHBA)   
Red Hat Enhancement Advisory (RHEA)   
Red Hat Security Advisory (RHSA)   
   
## Package Manager Flatpak   
   
isolated packages, independent from host   
   
`flatpak` ... general command   
   
### Basics   
   
`list` ... list all packages   
`repair` ... repair broken packages   
`history` ... show history of Flatpak actions   
`search <text>` ... search for packages   
   
### Installation   
   
`install <remote> <package, location, url>` ... install a package, remote ... reppository, e.g. "flathub", optional   
`-u / --user` ... install it as a per-user installation   
`--system` ... install systemwide   
`update` ... update   
`uninstall <package>` ... uninstall   
   
`run <package>` ... runs a Flatpak package in a sandbox environment   
   
### Repositories   
   
`repo <location, url, file>` ... show information about repo   
`remotes` ... list known remote repositories   
`-u / --user` ... per-user installation   
`--system` ... systemwide   
`remote-add <name> <location, url, file>` ... add remote repository   
`remote-delete <name>` ...delete a remote repository   
   
## Create Debian-Packages   
   
1. Create directory somewhere e.g. ``helloworld``   
   
2. Create subdirectories   
--\> these will appeare in target system (not ``DEBIAN``, but rest)!   
(e.g. after installation, the executable file will be under ``usr/bin``)   
``usr/bin``   
``DEBIAN``   
   
3. copy sh/programm in ``helloworld/usr/bin``   
> [!TIP] remove .sh from your executable, otherwise you have to call your programm later as "helloworld.sh" and    not "helloworld"
   
4. Create file "control" under "``helloworld/DEBIAN/``":   
```
Package: helloworld   
Version: 1.0   
Section: misc   
Priority: extra   
Architecture: all   
Depends:   
Installed-Size: 1   
Maintainer: Me   
Homepage: abc.abc   
Description: print ou hello world   
```
   
--\> see more about sections in man-pages   
--\> ``priorities:``    
--\> ``Architecture:`` in generall all, "``i386``" for 32 Bit, "``amd64``" for 64 Bit   
--\> ``Depends:`` other packages the programm needs, call the name comma seperated   
   
5. Build from root-directory (not in folder helloworld, above):    
``dpkg -b ./helloworld helloworld.deb ``  
   
6. Install packages: ``dpkg --install helloworld.deb``   
   
7. Execute it: ``helloworld``   
--\> if you forgot to remove the .sh, you can execute it as ``helloworld.sh``   
   
## Managing Processes   
   
`systemctl start|stop|restart <service>` ... Starting, stopping, restarting a service   
   
`systemctl enable|disable <service>` ... Enabling or disabling a system service from starting up at system boot   
   
`systemctl enable --now <service>` ... start and enable at once   
   
`systemctl status <service>` ... checking on the status of a service:   
   
`top / htop` ... for memory and CPU usage   
   
`kill <pid>` ... terminating process   
`-SIGTERM or -15` ... allows the process to terminate hisself   
`-SIGKILL or -9` ... immediately stop   
   
`ps / ps lf` ... see processes   
`renice <number> <pid>` ... new nice number (priority number from -20 to 19, lower better)   
`-u` ... usernamen   
`-ef` ... processes in sys in detail   
`-eLf` ... information of every thread   
`ps aux` ... processes of all users   
`ps axo` ... specific attributes   
`ps au --sort=-%mem` ... processes sorted by %mem, highest at first (without - ... lowest at first)   
`ps aux | head -n1 ; ps aux | grep '[d]d '` ... searching for a specific process; first only the table header, so    its human readable, second is search, while the [d]d prevents grep to find hisself
   
--\> if cmd in ``[]``, from Kernel   
   
``pstree`` (in {} --\> threats)   
   
load average: w, top, uptime   
   
## Background Jobs   
   
`<command> &` ... e.g. updatedb &; put command in background   
   
`CTRL-Z` ... to suspend a foreground job (i.e., put it in background)   
`CTRL-C` ... to terminate it   
   
`bg` ... run a suspended process in the background   
`fg` ... run a background process in the foreground   
   
`jobs / jobs -l` ...shows background jobs   
   
## TuneD   
   
--\> [Redhat Docs](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/monitoring_and_managing_system_status_and_performance/getting-started-with-tuned_monitoring-and-managing-system-status-and-performance)
   
configures system setting dynamically dependig on usage   
--\> different profiles defines different priorities   
   
`tuned` ... activate   
`-d` ... start as daemon (background)   
`-l <file>` ... log, when no log file specified: ``/var/log/tuned/tuned.log``   
   
### Profiles   
   
`tuned-adm` ... general command   
   
`list` ... list available profiles   
`active` ... show active profile   
`recommend` ... recommend a profile for you   
   
`auto_profile` ... enable automatic profile selection mode, switch to the recommended profile   
`profile_mode` ... show current profile selection mode   
   
`profile_info <profile>` ... show profile information; without name: of current profile   
`verify` ... check, if current system settings match with current profile   
   
`profile <profile>` ... switch to given profile; can give more than one profile: it tries to merge (last highest priority); when no profile given: like ``tuned-adm list``
   
`off` ... unload tunings/profiles   
   
### Own Profiles   
   
can create own profiles (or copy and change existing ones) --\> ``man tuned-adm``    
predefined: ``/usr/lib/tuned/profiles/`` ; from user: ``/etc/tuned/profiles/``   
   
## Booting the system and GRUB   
   
### Configurations   
   
after initializing the hardware, GRUB2 will boot, GRUB2 starts the OS   
--\> menu, where you can choose different OS or some secure-boot options   
   
`/etc/default/grub` ... config-file, more configurations unter /etc/grub.d (dir)   
`grub2-editenv list` ... show some hidden options, e.g. if the menu before boot is hidden   
`grub2-editenv - unset menu_auto_hide` ... unhide the menu   
`grub2-mkconfig -o /boot/grub2/grub.cfg` ... save and create new configuration   
   
`grubby` ... for configuring grub (and zipl)   
`--info=<kernel-path>` ... show information of all boot entries; kernel-path: ``DEFAULT`` ... default kernel, ``ALL`` ... all kernels, ``<path>`` ... from this kernel
`--add-kernel=<kernel-path>` ... add new boot entry   
`--make-default` ... last added entry is default now   
`--set-default=<kernel-path>` ... set new default kernel   
`--remove-kernel=<kernel-path>` ... remove mathing boot entry    
`--update-kernel=<kernel-path> --remove-args="<arg>"` ... remove kernel argument   
`--update-kernel=<kernel-path> --args="<arg>"` ... add kernel argument   
--\> kernel-path can be ALL --\> all kernels   
   
### Targets   
   
`target` ... group of units; desired state of system   
Importent targets: ``graphical.target`` (GUI + Console), ``multi-user.target`` (Console), ``rescue.target`` (minimum)   
   
`systemctl get-default` ... show current target   
`systemctl list-units --type=target` ... activ and loaded units of Systemd   
`sudo systemctl isolate <target>` ... change target now   
`sudo systemctl set-default <target>` ... set target to default (permanently)   
   
to start in a target while booting:    
1. when GRUB2 show menu --\> '``e``' at first entry   
2. line with "``linux``" --\> append "``systemd=<target>``"   
3. ``Ctl+x``; system is booting   
   
### Reset Root-Password without permissions   
   
requirments: GRUB not hidden, no encrypted disk, no GRUB-password, physical access   
sometimes: Secure Boot-Safety disable, unlocked firmware   
--\> high risk   
   
works for Red Hat Enterprise Linux (tested)/Fedora/Rocky/Alma   
   
1. when GRUB2 show menu --\> '``e``' at first entry   
2. line with "linux" --\> "``ro``" to "``rw``"; remove "``rhgb quit``"; append "``init=/bin/bash``"   
3. ``Ctl+x``; shell is starting   
4. `passwd` ... change password   
5. `touch /.autorelabel` ... initializes relabling from SELinux for new passwd-file   
6. `sync` ... synchronizes changes, otherwise, the new password won't be set   
7. `exec /sbin/init` ... starts the OS   
   
for Debian/Ubuntu/Mint (not tested!)   
--\> probably Recovery Mode (resetting administration password)   
   
1. when GRUB2 show menu --\> '``e``' at first entry   
2. line with "linux" --\> "``ro``" to "``rw``"; remove "``rhgb quit``"; append "``init=/bin/bash``"   
3. ``Ctl+x``; shell is starting   
4. `passwd` ... change password   
5. `sync` ... synchronizes changes, otherwise, the new password won't be set  
6. `exec /sbin/init` ... starts the OS   
   
## Templating Images   
   
### Bootc   
   
Configuration file for describing OS   
--\> switch OS with apps, configurations, settings, ...   
   
Like a containerized sys / template of sys, you can exchange it with newer versions   
   
`Bootc status` ... information about current version, ...   
   
`Bootc switch <dir>` ... use this new version of container/OS/sys after reboot   
--\> used [quay.io](quay.io) in tutorial for dir   
   
## Swap   
   
extending RAM on normal storage devices   
   
`swapon --show` ... show swap partitions   
`df -h` ... show available memory, swap too   
   
1. Create Partition for swap   
2. `mkswap <device>` ... create swap   
3. `swapon <device>` ... activate swap   
4. write in fstab   
`UUID=<uid> none  swap  defaults  0 0`   
   
## Logging (Journalctl, ausearch)   
   
### journalctl   
   
`journalctl` ... show logs, easier to read   
`-r` ... reverse order   
`-n <number>` ... limiting logging entries   
`-u <system/process/...>` ... logs from specifig service (can be combined with ``-n``)   
`-p <priority>` ... shows only logs with special priority level   
`-o verbose` ... much more details (``-o`` more possibilities --\> see in man)   
`-b` ... since last boot, you can reference with a number to a specific boot (list-boots) - default: current boot   
`--list-boots` ... list boots   
``-S / -U``   
``--since "YYYY-MM-DD HH:MM:SS" --until "YYYY-MM-DD HH:MM:SS"`` --\> now, yesterday, tomorrow, -180 (three minutes before)/180 possible   
`-k` ... kernel-information (hardware issues)   
   
`journalctl | grep <word>` ... filtering   
`journalctl | tail` ... last entries   
   
### ausearch   
   
`ausearch` ... show logs, raw file, more detailed   
`-ts <time>` ... search for events before given time (date - time), words also possible: now, recent, this-hour, this-week, today, yesterday ...   
`-te <time>` ... same like ts, but with end time   
`-m <message-type>` ... search for specific message types (also comma separated list possible); many types, shown when left empty, avc for selinux denials, selinux_err, user_selinux_err   
`-i` ... interpret numeric values to text, e.g. UID to Name   
   
### logger   
   
`logger <message>` ... write \<message> in log   
`-i` ... log PID with each line   
`-n <remote site>` ... write to remote site and not local   
`-p <priority>` ... specify priority as number or as facility.level (man logger)   
`-t <tag>` ... mark every line with specified tag   

# For more efficiency

## Automated Jobs   
   
### Cron   
   
1. -- Preparing (Example)   
   
Set up a cron job to do a simple task every day at 10 AM. Create a file named \<file> with the following content:   
``0 10 * * * /tmp/myjob.sh ``  
If the machine is not up at 10 AM on a given day, anacron will run the job at a suitable time   
   
and then create ``/tmp/myjob.sh`` containing:  
``` 
#!/bin/bash   
echo Hello I am running \$0 at \$(date)  
``` 
   
`chmod +x /tmp/myjob.sh` ... and make it executable   
   
2. -- Loading Cron-Tab   
   
`crontab mycrontab` ... Put it in the crontab   
   
3. -- Verifying   
   
`crontab -l` ... and verify it was loaded   
``0 10 * * * /tmp/myjob.sh``   
   
``ls -l /var/spool/cron/student``   
``-rw------- 1 student student 25 Apr 22 09:59 /var/spool/cron/student``   
   
``cat /var/spool/cron/student``   
``0 10 * * * /tmp/myjob.sh``   
   
`crontab -r` ... remove it with   
   
4. -- Scheduling   
   
```
Help with Syntax (Wikipedia):   
┌───────────── Minute (0 - 59)   
│ ┌───────────── Hour (0 - 23)   
│ │ ┌───────────── Day of Month (1 - 31)   
│ │ │ ┌───────────── Month (1 - 12)   
│ │ │ │ ┌───────────── Day of week (0 - 6)   
│ │ │ │ │   
* * * * *  /path/program
```   
   
e.g. the following line in crontab will execute the program /bin/prog.sh every saturday ( day = 6 ) on 23:45   
``45 23 * * 6 /bin/prog.sh``   
   
`2-5` ... ranges possible too   
   
5. -- Alternative   
   
`crontab -e` ... write crontask direct into crontable   
   
### At   
   
at starts execution at a specific designated later time   
   
`at now + 2 days` ... now in 2 days command will be executed   
--> type in task   
   
`Ctl+D` ... to quit   
   
`atq` ... check on scheduled job   
`atrm <id>` ... remove   
   
--   
   
Create the file ``testat.sh`` containing:   

```   
#!/bin/bash   
date > /tmp/datestamp   
```

`chmod +x testat.sh` ... make it executable   
`at now + 1 minute -f testat.sh` ... queue it up with at   
   
`atq` ... You can see if the job is queued up to run   
``17      Wed Apr 22 08:55:00 2015 a student``   
   
``cat /tmp/datestamp`` ... Make sure the job actually ran   
``Wed Apr 22 08:55:00 CDT 2015``   
   
--   
   
Interactively, it is basically the same procedure. Just queue up the job with:  

```   
at now + 1 minute   
at> date > /tmp/datestamp   
CTRL-D   
atq   
```

### Sleep   
   
`sleep NUMBER[SUFFIX]`...   
   
Suffix:   
`s` ... for seconds (the default)   
`m` ... for minutes   
`h` ... for hours   
`d` ... for days   
   
sleep delays execution for a specific period, while at starts execution at a specific designated later time   
   
## Systemd-Units   
   
to manage it like a normal process   
see more here: [Devops.aibit.im](https://devops.aibit.im/de/article/how-to-create-manage-systemd-timer-units)   
   
1. Create an executable file (sh) (don't forget to give the permissions: ``chmod +x <file>``)   
   
2. Create Service Unit (best practice: under ``/etc/systemd/system`` as ``.service``)   
e.g.: 
```  
[Unit]   
Description=prints "Hello world all the time"   
   
[Service]   
Type=oneshot                                       #execute and the terminates   
ExecStart=/etc/systemd/system/helloworld.sh        #link to file   
User=abc                                           #optional: no run as root   
Group=abc                                          #optional: like user   
```

3. Create Timer Unit (best practice: under /etc/systemd/system as .timer)   
e.g.:   
```
[Unit]   
Description=Hello World minütlich ausgeben   
   
[Timer]   
OnBootSec=1min                                     #executes 1min after start   
OnUnitActiveSec=1min                               #after first run, run 1min later again -- repetation   
Unit=helloworld.service                            #what should be run   
   
[Install]   
WantedBy=timers.target                             #its a timer unit   
```   
Other options for ``[Timer]``   
``Persistent=true``                                     #as soon as possible after booting   
``OnCalendar=daily``                                    #when should timer start   
    ``hourly``: every hour   
    ``weekly``: every week (same as Mon *-*-* 00:00:00).   
    ``Sun *-*-* 10:00``: every sunday 10 o'clock.   
    ``*-*-15 14:30``: Am 15. every 15th day in month 14:30 o'clock.   
    ``Mon..Fri *-*-* 09:00``: Mon, Tue, Wen, Thu, Fri 9 o'clock.   
`OnUnitInactiveSec=<n>` ... after \<n> min/sec of inactivation run --\> repetation   
``AccuracySec`` ... systemd wake up process, so its not perfect 9:00:00 (+/- some seconds); standard: 1min 
``RandomizedDelaySec=10sec`` ... random delay till 10 sec   
   
4. Enable the timer unit (sometimes not nescessary): ``systemctl enable <Timer-unit>``   
   
5. Start timer unit: ``systemctl start <Timer-unit>``   
   
## Synchronize Directories   
   
``rsync <source path> <destination path>``   
   
`rsync <source path> <USER>@<hostname / IP address>:<destination path>` ... Local to Remote; user optional   
   
`rsync  <USER>@<hostname / IP address>:<source path> <destination path>` ... Remote to Local; user optional   
   
`-a` ... archive mode (recursive, keep permissions, timestamp, Symlinks etc.)   
`-v` ... verbose, more information in output   
`-u` ... skips files that are newer on the destination   
`-i` ... prints a short change summary for each file   
`-n / --dry-run` ... simulating transfer without changes (with -v)   
`--delete` ... deletes files from the destination that no longer exist at the source   
``--exclude='readme.txt'``   
``--exclude-from='exclude.txt'``   
`--progess` ... shows progress   
   
e.g. ``rsync --progress -avrxH --delete sourcedir destdir``   
   
## Compressing   
   
### gzip   
   
`gzip *`	... Compresses all files in the current directory; each file is compressed and renamed with a .gz extension   
`gzip -r <project>`	... Compresses all files in the \<project> directory, along with all files in all of the    directories under \<project>   
`gunzip <file>` ...	De-compresses \<file> found in the file ``<file>.gz``. Under the hood, the gunzip command is actually the same as ``gzip –d``
   
### bzip2   
   
bzip2 probably no longer in use   
`bzip2 *`	... Compresses all of the files in the current directory and replaces each file with a file renamed with a .bz2 extension   
`bunzip2 *.bz2`	... Decompresses all of the files with an extension of .bz2 in the current directory. Under the    hood, bunzip2 is the same as calling ``bzip2 -d``
   
### xz   
   
`xz *`	... Compresses all of the files in the current directory and replaces each file with one with a .xz extension   
`xz <file>`	... Compresses \<file> into \<file>.xz using the default compression level (-6), and removes    \<file> if compression succeeds  
`xz -dk \<file>.xz`	... Decompresses \<file>.xz into \<file> and does not remove \<file>.xz even if    decompression is successful  
`xz -dcf <file1>.txt <file2>.txt.xz > <file3>.txt`	... Decompresses a mix of compressed and uncompressed files to standard output, using a single command  
`xz -d *.xz` ...	Decompresses the files compressed using xz   
   
### zip   
   
`zip <backup> *`	... Compresses all files in the current directory and places them in the ``<backup>.zip``.   
`zip -r <backup>.zip ~`	... Archives your login directory (~) and all files and directories under it in ``<backup>.zip``.   
`unzip <backup>.zip`	... Extracts all files in ``<backup>.zip`` and places them in the current directory.   
   
### tar   
   
``tar -cvf /tmp/<backup>.tar <source path> ``  
`tar xvf <dir>.tar`	... Extract all the files in \<dir>.tar into the \<dir> directory   
`tar zcvf <dir>.tar.gz <dir>`	... Create the archive and compress with gzip   
`tar jcvf <dir>.tar.bz2 <dir>` ...	Create the archive and compress with bz2   
`tar Jcvf <dir>.tar.xz <dir>`	... Create the archive and compress with xz   
`tar xvf <dir>.tar.gz` ... Extract all the files in \<dir>.tar.gz into the \<dir> directory   
   
> [!NOTE] Information:
> You do not have to tell tar it is in gzip format   

# Administration

## Users   
   
`whoami` ... identify current user   
`who` ... identify current logged in users   
   
`-a` ... for more information   
   
`su <usr>` ... switch user   
`su - <usr>` ... switch user and start in his/her home dir   
`su -login <usr>` ... same like su - <usr>   
   
--\> `exit` or `Ctl+D` ... logout   
   
## Managing Users   
   
`useradd <username>` ... add user   
`-m` ... create homedir   
`-c` ... comment/fullname   
`-e` ... date, on which user will be disabled   
`-u` ... set uid   
   
``userdel <username>``   
`-r` ... to delete home directory   
   
> [!NOTE] Information:
> Every user gets User-ID. Delete a user will delete their number --\> ID can be reused (for shared systems and permissions important --\> lock user not deleted)
   
`passwd <usr>` ... changing password   
`echo <password> | passwd --stdin <usr>` ... for scripts e.g.   
`chage -l <usr>` ... when last password change --\> probably passwd can do it too   
   
`passwd -l <usr>` ... lock account (root will be able to lock in)   
`passwd -u <usr>` ... unlock account   
   
`id` ... shows actual user-id   
   
`usermod` ... modify users   
`usermod -s <Shell-Dir> <User>` ... changes the shell of a user   
   
`loginctl show-user <user>` ... show some login information   
   
`/etc/login.defs` ... configuration file, e.g. password expiry date (``PASS_MAX_DAYS``)   
   
## Group Users   
   
`groupadd <name>` ... new group   
`groupmod -n <new> <old>` ... rename group   
``groupdel``   
`groups <usr>` ... groups of usr    
`usermod -a -G <group> <usr>` ... adding to new group   
`usermod -G <groups> <usr>` ... remaining list of groups (deleting the groups, they are not mentionend because a stands for appending the groupfile of user)   
`gpasswd -d <usr> <group>` ... remove a user from this group   
   
see groups in ``/etc/passwd`` or ``/etc/group ``  
   
RHEL: group "``wheel``" --\> standard group who can use sudo-command   
   
## Permissions    
   
reprented with 9 characters:   
r... read, w... write, x... execute, -... no permission   
first 3: permissions for user   
next 3: permissions for group   
last 3: permissions for other (not user AND NOT group)   
   
``rwxrw-r--`` --\> all permissions for user, read and write for group, read for other (not user AND NOT group)   
   
represented with numbers:   
4... read, 2... write, 1... execute   
first number for user   
second for group   
last for other   
   
764 --\> same as above   
   
set permissions:   
`chmod +r <filename>` ... '-' to take the permissions, '=' exact this permissions, w,x for other permissions   
`chmod o+rx` ... give others the permission to read and execute   
`chmod 755 <filename>` ... more granular   
   
``ls -l <file/dir>``   
`ls -al | grep <filename>` ... see permissions   
`ls -ld <dir/file>` ... see permissions   
   
`chown <owner> <file>` ... edit owner   
`-R` ... for all files in this dir   
   
`chgrp` ... editing group for file   
`chown <usr>:<group> <file>` ... can leave usr empty   
   
> [!NOTE] Information:
> Run a executable code inside a file needs rx, because it has to read the code
  
> [!NOTE] Information:
> To cd in a dir, need x   
   
Sticky Bit: only owner can delete   
represented with t on last digit, T when "other" has no x   
representation with numbers: +1 before usual permissions, e.g. "1755"   
   
Setuid Bit: operates in dir with uid of owner   
represented with s on 3rd digit, S when "user" has no x   
representation with numbers: +4 before usual permissions, e.g. "4755"   
--\> e.g. script executable only as root, but normal users should use   
   
Setgid Bit: operates in dir with gid of owner   
represented with s on 6th digit, S when "group" has no x   
representation with numbers: +2 before usual permissions, e.g. "2755"   
--\> new files get gid as owner   
   
### Finding Permission   
   
`find -perm 755` ... files with exact this permission   
`find -perm -755` ... this or more permissions   
   
`find -perm -755 -type f -exec chmod 600 {} \;` ... every founded file --\> change permission to 600   
   
### Access Control Lists (ACL)   
   
for granular permission-administration   
   
`getfacl <file>` ... get acl entries of file   
`-a` ... access, diesplay acl entries   
`-R` ... recusiv, show all acl entries   
   
`setfacl <options> <file>` ... set acl entries   
`-m / -M` ... modify acl entry of file (M) / dir (m)   
`-x / -X` ... remove acl entry of file (X) / dir (x)   
`-d` ... set default (for all files in subdirs and files created in future)   
`-k` ... remove default   
`-b` ... remove all entries   
`--test` ... show options that should be applied   
`-R` ... recursive, to all files and subdirs   
   
`user:<user/uid>:<permission>` ... ACL entry; set permissions   
`u:<user/uid>:<permission>` ... same   
--\> permissions: numeric or r,w,x, X ... has already execution rights or is dir   
--\> Whitespace between : ... no one   
--\> instead of u/users: g/group or o/other   
   
`default:` / `d:` ... before normal expression of ACL entry to set default   
   
examples:   
`setfacl -m u:tom:r file` ... tom can read file additionally   
`setfacl -d -m u:tom:rX dir` ... tom can access dir and all subdirs and subfiles in future generated   
`setfacl -x g:staff file` ... removing acl entry from group staff   
   
### sudo   
   
--\> general information: [More Rights](#more-rights)   
   
`usermod -a -G <group> <usr>` ... adding to new group; to priviledge a user to use sudo, add to group ``sudo``    (RHEL, Fedora, SUSE: ``wheel``)
   
> [!CAUTION]  
>ATTENTION: before editing sudoers-file, '``sudo -i``' --\> subshell, when locked out, then there is a way to take back the changes   
>**NEVER CHANGE SUDOERS WITHOUT VISUDO!**   
   
   
`/etc/sudoers` ... configuration file   
   
`visudo -f /etc/sudoers.d/<file>` ... drop in file as extension of normal configuration file --\> \<file> ...    whatever you want
--\> better for configuration and managing; recommended   
   
--\> priority of rules ... order of entries   
   
in file:   
``<usr>    <host>=(<as which user>:<as which group>)    <cmd> ``  
--\> instead of users: ``%<group>`` possible   
--\> `<host>` ... in general "ALL"   
--\> `<cmd>` ... always as absolute path, e.g. ``/usr/bin/systemctl restart httpd``   
--\> e.g. `root    ALL = (ALL:ALL)    ALL` ... user root can do anything as everyone   
   
`NOPASSWD:` ... in front of \<cmd>; no sudo-password requiered   
--\> no scripts from users --\> can be easily changed and executed as root; only scripts from root and only when nescessary   
--\> e.g. ``%developer ALL=(root) NOPASSWD: /usr/bin/systemctl restart httpd``   
   
`<aliastype>     <NAME> = <list>` ... like variables   
--\> aliastypes: User_Alias ; Runas_Alias ; Host_Alias ; Cmnd_Alias   
--\> NAME always capital letters   
--\> e.g. ``User_Alias     FULLTIMERS = millert, mikef, dowdy``   
--\> e.g. ``Cmnd_Alias    DOWN = /sbin/shutdown, /sbin/reboot, /usr/sbin/pm-suspend, /usr/sbin/pm-hibernate``   
> [!NOTE] Information:
> ",", "\", ":", "=" ... escaped with \   
   
`Defaults timestamp_timeout = <minutes>` ... asks between every \<minute> for sudo-password (Default 15)   
--\> ``0`` for immediately; ``-1`` for never again   
--\> ``Defaults:<user>    !authticate`` ... never ask this user   
   
## Network settings   
   
### iptables   
   
`ip addr show` ... show information   
`ip addr show <interface>` ... show information of specific interface   
   
`ip link set eth0 up` ... set NIC eth0 up (or down)   
`ip addr add dev eth0 192.168.0.2/24` ... configure NICs   
`ip netns add <netOne>` ... set namespace   
   
`iptables -L` ... show ip tables   
   
`ip route show` ... show more   
   
### nftables   
   
add rule in nftable "inet filter", in chain input, icmp-Protocol will be dropped   
``nft add rule inet filter input ip protocol icmp drop``    
   
only ssh on ssh-port    
``nft add rule inet filter input tcp dport 22 accept ``  
``nft add rule inet filter input drop``   
   
forwarding packages to network   
``nft add rule inet filter forward ip daddr 192.168.2.0/24 accept``   
``nft add rule inet filter forward drop``   
   
``nft add rule inet filter output ip protocol icmp log prefix "ICMP-OUT-"``   
   
``nft add set inet filter blacklist { type ipv4_addr \; timeout 60s \; }``   
``nft add rule inet filter input ip saddr @blacklist drop``    
``nft add rule inet filter input tcp flags syn limit rate over 10/seconds \ add @blacklist { ip saddr } drop``    
   
### Interfaces   
   
`/etc/network/interfaces` ... configure without networkmanager   
   
`auto <interface>` ... activates interface after boot automatically   
   
### NetworkManager   
   
`Profile` ... how interface behave   
   
`nmcli device` ... show hardware   
   
`nmstatectl show <interface>` ... show configuration of interface   
   
`nmcli connection show <profile name>` ... profile name optional   
`nmcli c s <profile name>` ... profile name optional   
   
`nmcli connection add <...>`   
e.g. ``nmcli connection add con-name datacenter type ethernet ifname enp7s0 ipv4.method manual ipv4.address <IP> ipv4.gateway <IP> ipv4.dns "<IP>,<IP>"``  
--\> create a profile with name datacenter, which is a ethernet-type with the interface enp7s0. Set it manually to the ipv4-addresss \<IP> and the gateway is this one \<IP>. It will have two dns servers, \<IP> and \<IP>. Default Subnet-mask: 32
   
`nmcli con modify <...>`   
e.g. ``nmcli con modify ethernet1 ipv4.addresses <IP>``   
e.g. ``nmcli c modify ethernet1 +ipv6.addresses <IP>``   
e.g. ``nmcli c modify ethernet1 -ipv6.addresses <IP> ``  
--\> same way like above   
   
`nmcli c up <profile name>` ... bring up connection, can also be interface; don't forget when modified!   
   
`nmcli con del <profile>` ... delete profile   
   
--\> ``nmtui`` ... network manager more intuitive   
--\> ``man nmcli-examples``   
   
### DNS   
   
define Hostnames under ``/etc/hosts``    
--\> pay attention to the comments ``#``   
   
`/etc/nsswitch.conf` ... order of resolving names   
   
`getent hosts <hostname>` ... show the IP-Address of hostname   
   
`/etc/resolv.conf` ... nameserver   
   
`nmcli con modify <interface> +ipv4.dns <IP>` ... add DNS-Server   
   
### Network Name Spaces   
   
`ip netns add <name>` ... add Network Nmespace    
   
add veth-path (virtual ethernet):   
``ip link add veth1 netns netOne type``    
``veth peer name veth2 netns netTwo``   
   
execution of ``/bin/bash`` in network   
``ip netns exec netOne /bin/bash``    
   
ip address show   
1: `lo: <LOOPBACK> mtu 65536` ...   
2: `veth1@if2: <BROADCAST,MULTICAST> mtu 1500`...   
``link/ether 96:97:d1:7c:42:f6 brd ff:ff:ff:ff:ff:ff link-netns netTwo ``  
   
### Ports   
   
possible with netstat   
   
`ss` ... a list of open non-listening sockets (e.g. TCP/UNIX/UDP) that have established connections   
`-l` ... a list of open listening sockets (e.g. TCP/UNIX/UDP) that have established connections   
`-o` ... state established '( dport = :ssh or sport = :ssh )' ... Display all established ssh connections. (same way    tcp, udp, http, ...)  
`-p` ... processes using sockets   
--\> man-page   
--\> sudo shows process names   
   
--\> port-forwarding --\> Firewall   
--\> port set to listen --\> Firewall / SELinux   
   
### Ping   
   
for debugging   
   
``ping <IP> ``  
`-4` ... ipv4 only   
`-6` ... ipv6 only   
`-c <number>` ... send \<number> ping packages   
`-i <seconds>` ... wait \<seconds> between sending next package   
   
   
### LLDP (lldpd)   
   
debugging of physical network on layer 2 (and not 3)   
has to be installed on both systems   
   
`lldpctl` ... show neighbors   
`lldpctl <interface>` ... show information and neighbors of this interface   
`lldpctl -f json` ... output to json   
   
## Firewall (Firewalld)   
   
### Concept   
   
Firewalld works with zones, in which services and access to ports are allowed or not   
--\> e.g. public, home, trusted, drop, ...   
--\> every interface/IP/... is located within a zone (only one or no zone possible!)   
--\> man firewalld for conceps   
   
### General   
   
`firewall-cmd` ... general control over firewalld (``man firewall-cmd``)   
   
`--zone <zonename>` ... all option effects only this zone, otherwise the default zone (list-options too)   
`--permanent` ... will remember after reboot or reload   
   
### Show Information   
   
`--state` ... schow status of firewalld   
``--get-default-zone``   
`--get-zones` ... show predefined zones   
`--get-active-zones` ... shows active zones with interface   
`--list-all` ... more information to active zones, e.g. which services are allowed to use zone; "rules"   
`--list-interfaces` ... show interfaces of default zone   
`--list-sources` ... list all known sources   
   
`--show-services` ... show every known service by firewalld   
`--info-service` ... show service information, ports, protocols, source-ports and so on   
--\> services bundles ports and protocols under one name --\> service is given, all required ports and protocols   
--\> also under ``/usr/lib/firewalld/services/``   
--\> there some more specifications, e.g. allowed protocols and ports   
   
### Managing   
   
Routing information: rules priority in this order Source, Interface, Default Zone/Interface   
--\> when IP mathes source, this ruleset (no other)   
--\> when IP don't match any source and don't came from an interface --\> default zone   
   
`--new-zone <zonename>` ... create new zone   
`--delete-zone <zonename>` ... delete zone   
`--path-zone <zonename>` ... show path to configuration file of zone   
   
`--add-service <service>` ... add service, e.g. http or ssh, as allowed in zone (--\> --info-service)   
`--remove-service <service>`  ... remove service as allowed   
   
`--add-port <port>/<protocol>` ... open port for specific protocol in zone, e.g. 8080/tcp   
`--remove-port <port>/protocol>` ... close port    
   
`--change-interface <interface>` ... change zone of specific interface   
`--remove-interface <interface>` ... removes interface from zone   
`--add-interface <interface>` ... add interface to zone   
> [!NOTE] Information:
> Have to be managed by NetworkManager - otherwise, it behaves different (--\> ``man firewall-cmd``)   
   
`--add-source <IP/MAC>` ... binds a specific MAC/IP to zone, IPset possible (:separated)   
`--remove-source <IP/MAC>` ... remove specific MAC/IP from zone   
`--change-source <IP/MAC>` ... change zone of specific IP/MAC, when no zone, than behaves like add-source   
`--\> routes specific IP/MAC/`...-addresses from other computers/... to another zone   
   
`--reload` ... update settings and refresh   
   
### Rich Language   
   
more complex firewall settings, extends the current zone elements   
   
rule is part of a zone   
--\> one zone, many rules   
--\> if some interact/contradict, first rule matches wins (like normal firewall)   
--\> man-page is your friend   
   
`firewall-cmd --list-rich-rules` ... show all rich rules   
   
`firewall-cmd --add-rule 'rule <source> <destination> <option> <log> <audit> <action>'` ... general, every parameter is optional except option   
``--remove-rule '<rule>'``   
   
rule:   
`family="ipv4"` ... optional, or ipv6, empty --\> for both   
`priority="<number>"` ... number from -32768 to +32768, lowest wins   
--\> negative before other rules, then log, deny, allow, 0 (default), then positive   
--\> same priority, then log, deny, allow   
   
source:   
`source not <address>` ... "not" optional, address can be: ``address="<ip>"`` , ``mac="<mac>"`` , ``ipset="<ipset>"``   
   
destination:   
`destination not <address>` ... "not" optional, address can be: ``address="<ip>"`` , ``mac="<mac>"`` , ``ipset="<ipset>"``
   
option (only one):   
`service name="<service>"` ... rule for service   
`port port="<port> protocol="<tcp/udp/sctp/dccp>"` ... rule for specific port   
`protocol value="<protocol>"` ... rule for specific protocol   
`forward-port port="<port>" protocol="<tcp/udp/sctp/dccp>" to-port="<port>" to-addr="<IP>"` ... port    forwarding, no action allowed in rule
--\> e.g. rule family="ipv6" source address="1:2:3:4:6::" forward-port to-addr="1::2:3:4:7" to-port="4012"    protocol="tcp" port="4011"
   
Log/Audit:   
--\> Man-page   
   
Action (only one):   
``accept``   
`reject <type>` ... type="\<value>" optional, can only block some specific packages like icmp   
``drop``   
--\> every can limit, for logging; ``limit value="<value>"``; e.g. 2/m --\> 2 per minute   
   
### Port forwarding   
   
--\> rich rules for more controll   
--\> firewall-cmd possible   
   
`firewall-cmd --add-forward-port port=<port>:proto=<protocol>:toport=<port>:toaddr=<IP>` ... toport and toaddr optional   
`--timeout <time>` ... \<number>s/m/h --\> specific delay, default seconds; then no ``--permanent``   
   
`firewall-cmd --remove-forward-port port=<port>:proto=<protocol>:toport=<port>:toaddr=<IP>` ... toport and toaddr optional   
   
## Remote Control (SSH, transfering files)   
   
### Connection - The Basics   
   
`ssh <user>@<connection>` ... IP or dns-name; ``ssh <ip>`` possible too   
`exit` ... ending a session   
   
`ssh -i <pub-key of user/ansible/...> <target ip>` ... connection to remote with keys (next subsection)   
   
`sshd -t` ... test mode   
   
`/etc/ssh/ssh_config` ... configuration path --\> e.g. deactivate password authentification   
   
### Configure SSH-keys   
   
Client / local site:   
`ssh-keygen -t ed25519 -C <comment>` ... generate keys   
--\> type ``ed25519`` (more secure)   
--\> Press enter if it ask you where to save - if you have more, other as ``.ssh/<name of key>`` (dir ``~/.ssh`` have to exist); for Windows: same xD   
--\> Passphrase: type whatever I want (Ansible: no passphrase)   
   
--\> Keys now stored under .ssh: .pub --\> public key (Comment behind, type in the beginning)   
   
`ssh-copy-id -i <.pub file> <target-ip>` ... Copy public key to remote site (and target user); for Windows: use    scp or sftp (next subsection) instead of ssh-copy-id; but it can be more complicated (typical Windows...)   
--\> `i` ... inputfile   
   
now on remote site: --\> ``ssh <IP>`` --\> Asking for passphrase now :D   
`ls -la .ssh/<`...>authorized_keys ... keys stored here (for Linux)   
   
### Tips   
   
> [!NOTE] Information:
> for \<e.g. ansible>: add a new key (not the key from user)   
--\> Watch out, what's prompted: sometimes original and not \<e.g. ansible>-passphrase   
--\> for \<e.g. ansible> direct connection   
   
`eval $(ssh-agent) && ssh-add` ... ask for passphrase and save it in ssh-agent   
--\> if you don't want to type in the passphrase every time: ssh-agent is running in the background   
--\> no more typing the passphrase ... but not really permanent   
   
### SCP   
   
transfering files via ssh   
   
`scp <source file> <destination file>` ... ssh copy   
--\> for remote sites: ``<user>@<IP/DNS-Name>:<path>`` e.g. ``ben@172.18.211.140:/home/ben/.ssh``   
--\> source or destination can be remote   
   
### SFTP   
   
transfering files via ssh   
   
`sftp <user>@<connection>` ... establish SSH-connection; IP or dns-name; ``sftp <ip>`` possible too   
`-i` ... identity file (like ssh)   
`-P` ... specific port   
--\> now Interactiv commands   
   
`exit` ... ending a session   
   
`cd, chmod, chgrp, chown, cp, df, ls, mkdir, rm, pwd` ... like normal Linux (see further sections), but for remote    site
   
`get <remote path> <local path>` ... Download, take remote path and copy to local path; when local not    specified, same like remote   
`-p` ... copy permissions and access times too   
`-R` ... copy recursivly   
   
`put <local path> <remote path>` ... Upload, same like get, but other direction: from local to remote      
`-p` ... copy permissions and access times too   
`-R` ... copy recursivly   
   
`lmdir <path>` ... like mkdir; for local site (see further sections)   
   
`lcd` ... like cd; for local site (see further sections)   
   
`lpwd` ... like pwd; for local site (see further sections)   
   
## Administration settings   
   
### Change Hostname   
   
`hostnamectl` ... show status (also: ``hostnamectl status``)   
`hostnamectl hostname <new hostname>` ... new hostname (also with "")   
   
### Change time   
   
`Chrony` ... time service   
   
`chronyc tracking` ... show general information   
`chronyc sources -v` ... show sources where time sync came from   
--\> /etc/chrony.conf (pool-server)   
   
`date` ... show actual date and time   
`timedatectl` ... show status (also: timedatectl status)   
`timedatectl set-time YYYY-MM-DD HH:MM:SS` ... set time   
   
`list-timezones` ... list timezones   
`set-timezone <timezone>` ... set timezone   
--\> more in man timedatectl   
   
### Time Convertion   
   
`date -d "Dec 12 2014 15:00:00" +%s` ... to epoch time   
`date --date @1418414400` ... from epoch time   
   
### NTP server   
   
--\> useful for enterprise users   
   
--\> as client to get exact time and date from NTP-server   
   
`/etc/chrony.conf` ... configuration file for adding or deleting new NTP servers   
``<server/pool> <IP/DNS> iburst``   
--\> ``server``: specific server; pool: set of servers   
--\> ``iburst``: make changes effect   
   
`systemctl restart chronyd.service` ... restart service to reload changes   
   
--\> as server   
   
1. set time source (like NTP client)   
2. configure file ``/etc/chrony.conf``   
`allow <network>` ... allow \<network> to get time from this NTP server   
3. `firewall-cmd --add-service ntp --permanent` ... NTP is allowed to be accessed in network   
4. `firewall-cmd --reload` ... change take effect   
   
## Managing Storage   
   
### Basics   
   
`lsblk` ... shows devices, partitions and mountpoints (most mentioned as "device")   
`-f` ... shows file system and UUID   
   
`df` ... information about file system space usage   
`-h` ... human readable   
`-T` ... print type   
`df <mountpoint>` ... shows only mountpoint   
   
### Mounting   
   
`mount <device, remote> <mountpoint>` ... will attach the filesystem contained in the disk partition associated    with the \<device>, e.g. ``/dev/sda5``, device node into the filesystem tree at the mount point (makes a file system in this directory)
> [!NOTE] Information:
> Mountpoints typically under ``/mnt`` --\> create a dir, e.g. ``/mnt/ssd_backup`` ! 
   
> [!NOTE] Information:
> mounted device have to have file system   

`-a` ... mount all --\> ``/etc/fstab``   
`-t <type>` ... define filesystem type, e.g. for nfs   
   
`umount <mountpoint>` ... NOT uNmount   
   
`findmnt <mountpoint>` ... shows mounted device   
`--verify` ... search for errors   
   
### fstab   
   
Making mounting permanent   
--\> ``man fstab`` !   
   
write it in /etc/fstab   
``<Device identification>   <mountpoint>   <fs type>   <options, often "defaults">   <dump, often "0">      <fsck>``
   
device identification:  
often UUID (label possible too), often path is not stable!   
`blkid <device>` ... device path (/dev), have to have file system (!), when no device given: every device will    shown
> [!NOTE] Information:
> for LV path is stable because of mapper (--\> LVM)   
   
options:   
often "defaults"   
ro (read.only), noexec (no execute), _netdev (network device, e.g. nfs), nofail (when disappeared, no error;    only recommended for DVD, USB, ...)
   
fsck: check fs if there are any errors (in this order)   
--\> for xfs / often default: 0   
--\> when root and ext4: 1   
--\> for any other file system (often ext4): 2   
   
`systemctl daemon-reload` ... when failure, systemd don't know the mountpoint   
   
> [!WARNING] Don't test it with a reboot (could go into safety mode)!   
1. umount device   
2. test it with ``mount -a``   
3. reboot system, when no failure, control with df   
   
### Directory Information (Mounting)   
   
partition sda is very often your root-sys!   
other devices often sdb, sdc, ... ; sda2, sda3, ... numbers other partitions on device   
not stable, after reboot new mapping possible!   
   
most devices under ``/dev`` --\> Hardware is always there!   
Troubleshooting, when device is not under ``/dev``:   
- ``lsblk`` --\> device listed?   
- Hardware issue?   
- ``journalctl -k`` for kernel errors   
   
### autofs   
   
Mounting on demand --> mounted, when user want to access, then umount   
--\> good for many mounts, mountmanaging, when many servers, but not every server is permanent reachable --\> more performance while booting   
   
> [!NOTE] Information:
> directories will be created by autofs   
   
`/etc/auto.master.d/<name>.autofs` ... Master-Map, managing dirs, set the rules for the mounts, \<name> --\>    whatever you want
``<mountpoint>  <Map File>  --timeout=<seconds>``   
--\> e.g. ``/mnt/auto  /etc/auto.<name> --timeout=30``   
   
`/etc/auto.<mountpoint name>` ... Map File, which dirs should appear under this mountpoint; mountpoint name --\> don't have to, can choose whatever you want; Mountpoint is defined in Master-Map   
``<subdir> <options> <mount device, remote>``   
--\> e.g. ``daten   -rw,sync        172.17.37.27:/srv/nfs/share ``  
--\> options: optional, don't forget "``-``" befor options   
--\> rw, ro, sync, soft (after a while error), hard (waiting till response)   
   
`systemctl reload autofs` ... restart service, so changes can take effect   
   
> [!NOTE] Information:
> owner of files in share are "``nfs``"   
   
### File Systems   
   
`mkfs <device>` ... create a file system on device (mountpoint), usually for hard disks; default filesystem ext2   
`-t` ... specifies filesystem; e.g. ext2, ext4, xfs   
   
`mkfs.ext4 <device>` ... short version of ``mkfs -t ext4 <device>``   
`-L <name>` ... set label   
   
`mkfs.xfs <device>` ... short version of ``mkfs -t xfs <device>``   
`-L <name>` ... set label   
   
--\> Label has same function like UUID   
   
`ext4` ... default in Debian, Ubuntu, Mint; default developed with Linux-Kernel   
`xfs` ... default in Red Hat, Fedora, NAS-Devices ; higher performance, cannot made smaller, no recover for removed files   
`btrfs` ... Copy-on-Write-System with Snapshots (sometimes Nextcloud)   
   
`ntfs` ... modern Windows   
   
`FAT32` ... old USB   
`exFAT` ... modern USB   
   
`apfs` ... Apple Devices   
   
> [!NOTE] Information:
>
>`Ceph` ... distributed file system (Proxmox)   
>`NFS` ... Network File System   
>`SMB` ... Server Message Block   
   
How to attach an empty storage:   
- create a file system   
- create a mountpoint, e.g. ``/mnt/ssd_backup``   
- mount device   
- now usable   
   
### Creating partitions   
   
`fdisk <device>` ... interactive, device has to be free   
   
`parted -l` ... show connected devices   
`parted <device> mklabel gpt` ... create partitiontable   
`parted <device> mkpart <name> <start> <end>` ... name or type (for GPT name, for MBR type)   
--\> start, e.g. 1MiB (first partition recommended starts on 1MiB)   
--\> end, e.g. 1GiB (not the size!), 66% --\> till 66% of disk   
   
`parted rm <device> <partition number>` ... remove Partition >partition number>   
   
### Network File Share (NFS)   
   
Create NFS-Share:   
   
1. Create a dir (usually ``/srv/nfs/share``)   
   
2. Edit permissions for a normal user (otherwise, read and write will not work later)   
   
3. Edit ``/etc/exports`` (man exports)   
`<dir> <client>(<options>)` ... no space between client and brackets!   
   
`client` ... IP, hostname, network (``10.0.5.0/24``), Regular Expressions, ...   
options: Comma separated   
`rw, ro` ... read/write, read only   
`sync` ... default, first, changes have been written on disk before changes are committet   
`async` ... changes don't have been written on disk before answer request   
`root_squash` ... default, maps root user of client to anonymous uid/gid   
`no_root_squash` ... root = root   
`all_squash` ... all user will be maped to anonymous uid/gid   
   
4. `systemctl enable --now nfs-server` ... activate nfs   
   
5. ``exportfs``   
`-r` ... reexport all dirs, "resync" from /etc/exports   
`-a` ... all dirs   
`-v` ... verbose   
`-s` ... show current export list from /etc/exports   
   
6. `firewall-cmd --add-service nfs` ... add nfs to allowed service in firewall   
   
7. `firewall-cmd --reload` ... reload firewall settings   
   
8. mount NFS-Share to Client   
   
`showmount <NFS-Server>` ... show mounts of NFS-Server   
`-e` ... show export list   
`-d` ... list mounted dirs of client   

# Advanced Section

## Logical Volume Group (LVM)   
   
--\> "virtualisation of storage"   
--\> extends chapter "Managing Storage"   
   
### Show Informations   
   
`Physical Volume (PV)` ... physical storage, partition   
`Volume Group (VG)` ... groups every physical volume   
`Logical Volume (LG)` ... a file system within the volume group   
   
`pvs` ... information about PV's   
`vgs` ... information about VG's   
`lvs` ... information about LV's   
   
same, but more information:   
``pvdisplay``   
``vgdisplay``   
``lvdisplay``   
   
### Creation   
   
`pvcreate <device>` ... initializes PV on a device, to belong to LVM; will overwrite partition!   
Reminder: Devices (``lsblk``) under ``/dev``   
   
`vgcreate <name> <device>` ... generate new VG and adds PV; will pvcreate on device automatically, when pvcreate was not made before; VG cannot be empty   
Reminder: Devices (lsblk) under /dev   
Technical: writes meta data on device, so device know to which VG   
   
`lvcreate -n <name> -L <size> <VG>` ... creates logical volume; minimum   
`-L <size>` ... defines size, e.g. 500M   
--\> man-page really good, raid and thin provisioning possible   
--\> create file system and mount it (mounting with LV path or device (not LV-intern!) UUID, in general ``/dev/   <VG>/<LV>``!
--\> accessible under ``/<mnt dir>/<VG>/<LV>`` --\> link made by mapper   
   
`/dev/mapper` ... shows links from mapper   
   
### Extending Storage   
   
`lvextend -L +<size> <LV>` ... extend LV, size e.g. +300M   
--\> LV path or LV name (
  > [!WARNING] LV name not unique! (only in VG), VG/LV or mapper-path possible too
     
`lvextend -L <size> <LV>` ... resize exactly on size   
`lvextend -l +<size>%FREE <LV>` ... small l!, use \<size> available space for it, e.g. ``+100%FREE`` --\> use 100% of remaining space of VG   
`-r` ... resize file system automatically --\> otherwise LV extended, but file system remains on same size!   
   
resizing file system:   
`xfs_growfs <mountpoint of file system>` ... for xfs, extend file system on hole device   
`resize2fs <device>` ... for ext4, extend file system on hole device   
   
`vgextend <name> <device>` ... extends VG with \<device>, when VG exists; will pvcreate on device    automatically, when pvcreate was not made before   
   
### Shrink Storage   
   
xfs cannot shrink!   
only ext4, but have to be unmounted; fs first, then LV (can delete data permanently!)   
`lvextend -L -<size> <LV>` ... extend LV, size e.g. -300M; LV name or LV path   
   
### Removing a device   
   
`pvmove <device>` ... move data from \<device> to another PV   
--\> then remove   
   
### Removing / Deleting   
   
unmount LV first! Don't forget ``/etc/fstab``   
   
`lvremove <LV>` ... remove LV   
--\> LV path or LV name 
> [!WARNING] LV name not unique! (only in VG), VG/LV or mapper-path possible too   
   
`vgremove <VG>` ... remove VG   
   
`pvremove <device>` ... remove LVM-disk-label from device   
   
## SELinux   
   
`getenforce` ... current SELinux mode   
   
`setenforce <0/1>` ... set 1 for enforcing mode, set 0 to permissive mode   
   
`sestatus` ... information about status of SELinux   
   
`/etc/selinux/config` ... Configuration file   
   
### Contexts   
   
every service is only allowed to access, when context is correct - even if the permissions are correct!   
   
`ls -Z <file>` ... see context of a file/dir   
--\> type always marked with ``_t``   
`ps -eZ <process>` ... context of processes   
`id -Z <user>` ... context of user   
`semanage fcontext -l` ... list all expected contexts (filter with grep) --\> man-page over 'semanage-fcontext'   
   
`semanage fcontext -at <context-type> <file/dir>` ... edit/add context to a specific file/dir   
--\> most common case: 403 Http   
  - control over setenforce or jornalctl, if error by SELinux   
  - list contexts with semanage (to see whats wrong, correct http-path e.g. is /var/www/html)   
  - correct contexts   
--\> examples man-page   
--\> for recursive changes use ``<dir>(/.*)`` (then don't forget ``"<dir>"``)   
--\> new files would inherit the context because of the policy   
--\> have to use restorecon for correct relabeling   
   
`restorecon <file/dir>` ... restore/correct contexts; used, when context edited with semanage and the context has to be changed for the underlaying files and directories   
`-r` ... recursive   
`-v` ... verbose, show informations   
   
`chcon -t <context-type> <file/dir>` ... same like semanage, but without creating a rule in policy (restorecon    would remove this change, because there is no policy rule); new files in a dir would not inherit the context   
   
### Booleans   
   
Boolean Policy Rules   
   
`getsebool -a` ... list all booleans (filter with grep)   
`getsebool <boolean>` ... show value of specific boolean   
`semange boolean -l` ... list all booleans, current values and descriptions   
   
`setsebool <boolean> <value>` ... enable/disable boolean; values: 1/on/true ; 0/off/false   
`setsebool <enable/disable> <boolean>` ... same   
`setsebool <boolean1>=<value> <boolean2>=<value> <...>` ... multiple rules at once   
`-P` ... persistent (otherwise, reset after reboot)   
`-V` ... verbose, more informations   
`-N` ... no reload in kernel   
   
``dnf install selinux-policy-doc``   
--\> access to special documentation   
--\> ``man <service>_selinux`` (--\> ``man -k``)   
   
### Ports   
   
every service is only allowed to access specific ports   
   
`semanage port` ... editing tool for ports   
`-l` ... list all service and their allowed ports (filter with grep)   
   
`semanage port -a -t <service-name> -p <protocol> <port>` ... add new port a service can listen to   
--\> service-name --\> see list   
--\> protocol often tcp, sometimes udp --\> more informations probably firewalld helpful   
--\> port, e.g. 8081   
--\> not shorter :')   
   
## Containerisation (Podman / Docker)   
   
### Concept   
   
containerisation, but deamonless unlike docker   
--\> rootless (more secure) (you can use it without sudo --\> use your dir and not root)   
--\> more integrated to systemd and SELinux   
--\> integrated in Red Hat environment (e.g. RHEL, OpenShif)   
--\> Kubernetes integration   
--\> compatible to each other (commands the same) (because of Open Containerisation Initiative (OCI))   
   
pods --\> allowing multiple containers to be managed as a group   
   
### Docker   
   
this guide handles Podman in detail, Docker has the same syntax (instead of podman use docker)   
--\> [quickref.me](https://quickref.me/docker)   
   
> [!NOTE] Information:
> On Red Hat machines, Podman is pre-installed and cannot used parallel with docker   
   
General commands and documentation   
   
`podman` ... general command   
`--version` ... version   
``--help``   
``man podman`` --\> on the end all man-pages listed   
`man containers.conf` ... see configuration file documentation (and where it is located)   
   
`info` ... show information   
   
### Images   
   
`search <keyword>` ... search for an image   
`image inspect <imagename>` ... show informations about image   
   
`images` ... list all local images   
`pull <imagename>` ... download image to local image storage; "run" pull automatically missing images (first match wins)   
`rmi <image>` ... remove image from local image storage   
   
> [!NOTE] Information:
> ubi10 image from RH provides an "Universal Base Image" for containers (current version 10); good    starting point
   
### Login and more images   
   
--\> Sometimes, the images in registry dosn't fit in the specifications   
--\> login to quay.io, registry.redhat.io (not registry.access.redhat.io), ... to download specific images   
   
`login <url>` ... login to registry   
--\> ``man podman-login``   
--\> saves login credentials   
--\> then pull from sites, where you can't pull without credentials   
   
`logout` ... deletes current login credentials   
   
`save <image>` ... save image to a local file or dir (location is unimportant) --\> default output to stdout (use  ``>`` )   
`--format <format>` ... docker-archive, oci-archive, docker-dir, oci-dir   
`-o <file>` ... write to a file   
--\> don't have to, only for systems without internet connection, backup systems without registry, ...   
   
`load <file>` ... load an image from image file to local image storage --\> now usable as normal image   
--\> nescessary for systems without registry   
   
### Own Images   
   
`build` ... create an image from a file   
`-t <name>` ... tag the image (default: latest)   
`-f <dir>` ... specifies container image (otherwise it will search in the current directory for container.yaml); url possible too   
`--format docker` ... create image from Dockerfile (otherwise, Containerfile)   
   
Containerfile / Dockerfile (without suffix)   
`FROM <imagename>:<tag>` ... Installing a image --\> pull image; base for all   
`RUN <cmd>` ... run somethin on that machine, e.g. dependencies like apt install -y coffee-maker   
`COPY <destination> <source>` ... Copy files from local system in image; e.g. source code (after that usually    run the code)   
`CMD [<cmd>]` ... Default command after start Container   
   
--\> after change, don't forget rebuild!   
   
### Show information   
   
`<container>` ... can be a list, e.g. con1 con2 ... name or id   
   
`ps` ... show running containers --\> same like "container ps"/"container list"/"container ls"   
`-a` ... show all containers   
`-f <filter-option>` ... filter list, e.g. ``name=<name>``, ``status=<status>``, ...   
   
`inspect <container>` ... show configuration (filter with grep)   
   
`logs <container>` ... show logs of container   
   
### Create containers   
   
`run <image>` ... create container   
`--name <name>` ... give container a name, don't forget "", when name not one word   
`-it` ... make stdin available for container ("interactive") and allocate a pseudo-tty   
`--rm` ... removes container and anonymous unnamed volume when container exits   
`-d` ... run container in background   
--\> e.g. ``podman run -dit --name DIT1 ubi10 bash``   
   
`attach <container>` ... bring container back in foreground (when started with -d)   
   
`-v <host-dir>:<container-dir>` ... mount a host-dir (with files in it) into container at container-dir   
--\> when no host-dir given, podman creates a random one   
`-v <host-dir>:<container-dir>:<options>` ... rw/ro; relabel host-DIR requiered for SELinux: z ... shared    (other container can use too); Z ... private (only this container)
   
### Managing containers   
   
`run <image> <cmd>` ... to execute a cmd (in ubi10)   
   
`start <container>` ... start container   
`restart <container>` ... restart container   
`stop <container>` ... stop container   
   
`rm <container>` ... remove container (from list too)   
`-a` ... remove all containers, which are not running   
`-f` ... force; remove no matter the state   
   
`exec <container> <cmd>` ... run a command in a running container   
   
`rename <container> <new name>` ... rename an existing container   
   
`update <options> <container>` ... add some configuration, comparible with run   
   
### Ports   
   
`run -p <port1>:<port2>` ... publish port, forwarding port to container; port1 --\> port, which should be    reachable (e.g. 8082, 87465); port2 --\> port, which is actual reachable from container (e.g. 80, 8080)   
`-P` ... publish all ports   
   
> [!NOTE] Information:
> Podman (and other unprevileged services) are not allowed to use port 1024 and below   
   
### Environment Variables   
   
`run -e <var> <value> <image>` ... give an environment variable to container (most images configurable with it)   
`run --env-file <file> <image>` ... give a file contains many environment variables (one each line) to container   
   
`exec <container> printenv <var>` ... print var   
`exec <container> env` ... print every environment variable   
   
Remember: `inspect <container> | grep -A<number> Env` ... show environment variables   
> [!NOTE] Information:
> EVERY var in plaintext   
   
`secret create <var> <value>` ... give container a secret; value can be a file, where many vars are stored (each line one)   
`--env=true` ... use secret as environment variable   
   
### Quadlets / Automation with Systemd   
   
--\> ``man podman-systemd.unit  `` 
--\> ``man podman-container.unit``   
not as complicated as it seems to be   
--\> not the same in docker!   
   
create a file (recommended: ``<name>.container``) and save under ``~/.config/containers/systemd/``   
   
file:   
```   
[Unit]   
Description=Write something useful   
   
[Container]   
Image=<image>   
ContainerName=<name>   
PublishPort=<published port>:<container-port>   
Volume=<Host-Dir>:<container-dir>:<options>   
Environment=<var>=<value>   
EnvironmentFile=<file>   
Exec=<cmd>    
   
[Install]   
WantedBy=default.target   
```   
   
--\> like podman run, every option has a line (see ``man podman-systemd.unit`` --\> table)   
   
--\> management by systemd   
--\> systemctl enable doesn't work --\> ``systemctl --user daemon-reload`` (after every change, the deamon look up and refreshs, starting the container)   
   
`systemctl --user <start/stop/...> <container>.service` ... managing over systemd   
--\> ``--user`` nescessary   
   
Problem: Podman start only when user is logged in   
`loginctl enable-linger <user>` ... process manager starts with boot and ends when system shutdown --\> container will be startet with boot   
``loginctl disable-linger <user> ``  
   
### More Automation   
   
--\> describes and starts hole environment   
--\> Podman: not per default available --\> recommended to use Pods   
--\> Docker more common   
   
`compose up` ... search for compose.yaml and create environment   
`-f <compose file>` ... compose.yaml   
`-d` ... detach, like run   

# Additional Topics

## Curl   
   
`curl <url>` ... show information about a http file of \<url> (in general), url can be a website, localhost,    ip, ...
`-v` ... verbose, show more information   
`-I` ... show header only, sometimes some general information   
   
## Git   
   
--\> [atlassian.com/git/glossary#commands](https://www.atlassian.com/git/glossary#commands)   
   
### Configuration   
   
``git config --global user.name "<username>"``   
``git config --global user.email "<email>"``   
`git config --global init.defaultBranch "main"` ... default default Branch, in general "main"   
   
### Create Repository   
   
`git init`  ... creates a Git repository in the working directory   
   
`git add <file>` ... git tracks now this file   
   
### Commit   
   
``git commit -am "<description>"``   
   
### Branches   
   
`git branch <branch name>` ... create new branch in working dir   
`git checkout <branch_name>` ... change to new branch   
`git branch -d <branch>` ... when changes are applied, there is no need for the extra branch; delete it   
   
### Merging   
   
--\> move back to branch, in which the changes should be applied (git checkout main)   
   
``git merge <branch_name, from which the changes came from>``   
   
## HTTP-Server   
   
### Simple Setup   
   
--\> [Red Hat Docs](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/deploying_web_servers_and_reverse_proxies/setting-apache-http-server_deploying-web-servers-and-reverse-proxies)
   
> [!NOTE] Information:
> directories can be different in other distributions, tested for RHEL 10 
  
> [!NOTE] Information:
> Made with Apache 2   
   
1. Install and start httpd   
   
2. open port in firewall, e.g. ``firewall-cmd --permanent --add-port=80/tcp`` ; ``firewall-cmd --reload``   
   
3. adding files to a dir (default ``/var/www/html``)   
> [!NOTE] Information:
> files (and dirs above!) must readable by the user, where http runs; Apache runs usually as user apache   

> [!NOTE] Information:
> SELinux context must be "``httpd_sys_content_t``", default in ``/var/www``   
   
4. restart httpd.service   
   
5. accessible under ``http://<ip/dns>/<file>.html``   
   
`httpd -S` ... show information   
   
### Configuration   
   
`/etc/httpd/conf/httpd.conf` ... configuration file   
--\> DocumentRoot, default route for files   
   
`/etc/httpd/conf.d/<file>.conf` ... for more configurations, e.g. muliple sites on one server   
   
Example:   
```
Listen 80   
<VirtualHost *:80>   
    DocumentRoot "/var/www/example.com/"   
    ServerName example.com   
    CustomLog /var/log/httpd/example.com_access.log combined   
    ErrorLog /var/log/httpd/example.com_error.log   
</VirtualHost> 
```  
--\> `Listen 80` ... port, on which Apache should open port --\> port 80 is open by default in main-config   
--\> `*--\>80` ... on this IP, port 80, this configuration   
--\> `DocumentRoot` ... this files   
   
```
<Directory "/srv/<dir>">   
  Require all granted   
</Directory>  
``` 
--\> if you want files somewhere else than ``var/www``   
   
--\> in general, Apache listen on port 80   
--\> don't forget port-forwarding (--\> Firewall) or enabling port (--\> Firewall; --\> SELinux (right context))   
   
### Security configuration   
   
`semanage fcontext -a -t httpd_sys_content_t "<dir>(/.*)?"` ... set right context, when not correct   
`restorecon -Rv <dir>` ... don't forget to apply changes   
   
`firewall-cmd --permanent --add-port=<port>/tcp` ; `firewall-cmd --reload` ... open port   
   
### SSL-Certificat and Certbot   
   
--\> secure connection (https)   
   
--\> [certbot.eff.org](https://certbot.eff.org/instructions?ws=apache&os=pip&tab=wildcard)   
   
## Cloud-Init   
   
- image, which can configure and install a systeme automatically   
- load it as img-file   
- not supported by every distro, but for the most like Debian- and Red Hat-based   
- not mounted as CDROM, mount as DISK   
--\> with script full automation of disk   
   
```   
#cloud-config   
users:   
  - name: rl   
    sudo: ['ALL=(ALL) NOPASSWD:ALL']   
    groups: sudo   
    shell: /bin/bash   
    ssh_authorized_keys:   
      - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINMoSFOPP8P0omZCr4pDebF0alwXxv4A569RhzalamLr rl_default   
    lock_passwd: false   
   
chpasswd:   
  list: |   
    rl:1234   
  expire: false   
   
ssh_pwauth: true     
         
package_update: true   
package_upgrade: true   
   
runcmd:   
  - touch helloworld.txt   
```   
   
> [!WARNING]: don't forget to set password!   

> [!WARNING]: first comment very important!   
   
## Red Hat specific   
   
### Registration   
   
`subscription-manager status` ... sho current status of registration   
   
`subscription-manager identity` ... show information about subscription   
   
`subscription-manager register` ... register for Red Hat-Subscription   
   
`subscription-manager repos --list-enabled` ... show Red Hat repos, which are enabled   
--\> also known as Content Delivery Manager (CDN)   
   
### Vulnerability Management   
   
`insights-client --register` ... Host get registered for insights   
--\> Collect metadata, scan sys for possible security risks   
--\> Cloud under "console"   
   
- Many things about secuity (errata, risks, …)   
   
### Red Hat Cockpit   
   
`systemctl enable --now cockpit.socket` ... enable cockpit   
   
- For servers   
- Full configuration-mgmt tool for everything like hypervisor software   
- Manage nearly every configuration like updates, software, firewall, networking, ...   
- webconsole   
   
Plugins: ``dnf search cockpit-*``   
   
### Command Line Assistant   
   
AI system inside Red Hat Enterprise Linux   
   
`c chat "Prompt"` ... same like ``c "Prompt"``   