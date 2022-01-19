## The Fall of Free Unix
In 1969, Bell Labs, a company owned by AT&T released Unix. Initially developed for their newly acquired computers, Unix was written in assembly to generate patent applications leading to much success and adoption internally. In 1973, a new version of Unix was released, fully re-written in C. Previously, as Unix was written in assembly, all programs written for Unix were tied to their computer hardware. With C, Unix and programs written with Unix were portable, meaning programs could much more easily be adapted for new or different hardware. Upon presenting their operating system, Bell Labs would see their software begin to spread and grow in development circles.

While created by an organization owned by AT&T, Unix was able to grow in use and thrive without the worries of any third-party developers. In 1956, the Eisenhower Administration ended an antitrust suit against AT&T by decreeing that AT&T could keep a specific manufacturing subsidiary in return for being barred from entering any industry other than telecommunications and all of its patents were to be licensed royalty-free. Regardless of the potential profits Unix may have shown for AT&T, they were legally unable to market the operating system. Thus, Unix was able to safely develop and become adopted without outside interference. 

In 1982 AT&T relinquished control of Bell Operating Companies by consent decree. This action would be in exchange for benefits, including being freed from its previous 1956 antitrust decree. This would allow AT&T to finally be able to market and sell within the computer industry. Without the previous restrictions AT&T would begin to market commercial Unix for hefty price-tags. While users of the previous free-licenses would be allowed to continue to use and develop them, they wouldn't be allowed to use new Unix versions without a commercial license. AT&T would enforce these new restrictions with litigation, leaving the development scene wary about continuing to develop using Unix. 

## Lackluster Competition
While the threat of litigation deterred many from continuing to develop using Unix's infrastructure, there were emerging efforts to introduce replacements to bridge the gap for new developers. 

In 1983, soon after AT&T was freed of the 1956 antitrust decree, Richard Stallman began the GNU Project which had the goal of creating a Unix-compatible software system made entirely out of free software. The GNU project lead to the creation of many pieces of software necessary for a system's use, including text editors, a command-line shell, and compilers. However while they were able to create many of the program's necessary for day-to-day use by end-users, they lacked many of the necessary lower-level software, most notably a kernel. 

The GNU project had began work on their own kernel, GNU Hurd, but the development stalled and the initial 1986 attempt at creating a kernel was abandoned and later attempts would come too late. A notable creation during this period of time by the organization was the GNU General Public License (GNU GPL) which was a software license that would guarantee the rights of end users to run, study, share and modify any software that was published under GNU GPL. The ability to publish software under the GPU GNL would be monumental in rekindling interest in development around Unix-like operating systems and be a critical factor in what set apart Linux from it's competition. 

First released in 1987, MINIX  was a Unix-like operating system that sought to fill the space threatened by litigation by AT&T. Utilizing microkernel architexture, Andrew Tanenbaum created MINIX and made the operating system's source code available to the public. While MINIX wasn't free, it was relatively cheap in comparison to previously established software, priced at only $69 dollars. This led to MINIX's adoption by many volunteer software developers at the time, but it did have flaws. MINIX was designed around a 16 bit operating instruction set, meaning that it wasn't able to utilize the newly available features that came with x86 processors which required 32-bit instruction sets. Even with MINIX's limitations in evolving hardware, an even bigger issue was its licensing agreement. While the source code was available to view, modification and redistribution of MINIX was completely restricted. In 2000 MINIX would alter it's license to become free and open-source but ultimately coming too late to maintain the scene's interest. 

## Linux Begins
<img align="right" width="200" src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/69/Linus_Torvalds.jpeg/330px-Linus_Torvalds.jpeg">
A hefty price tag for a commercial Unix license or a compromise on development ability with the much cheaper MINIX was a frustrating decision developers faced in the early 1990s. The GNU project and software released under the GNU GPL granted the development scene all the required software an end-user may need but without the necessary free and open source kernel, there was no fully free and open source operating system. That gap was exactly what lead Linus to begin his project that would become Linux.<br/>
<br/>
In 1991, Linus Torvalds began to create an operating system for his new PC. Using MINIX and a GNU Project C Compiler, the project was released through his university and alongside collaboration with other developers would be released under a GNU GPL license. The same year would see a high-profile lawsuit within the scene between AT&T and the owners of Berkeley Software Distribution (BSD), a free Unix-based operating system that had continued development after AT&T had began restricting licensing. Interest in Linux as the link for a free and open source operating system would see Linux develop rapidly and soon Linux would be able to run software initially developed for Unix. BSD, GNU, and MINIX users began to flock to Linux and soon, in 1994 Linux 1.0.0 was released, and suitable for use in production environments. 

<figure>
  <p><img class=scaled src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/69/Linus_Torvalds.jpeg/330px-Linus_Torvalds.jpeg"
    alt="St. Tropez">
  <figcaption>Saint Tropez and its
    fort in the evening sun</figcaption>
</figure>
figure {
  float: right;
  width: 30%;
  text-align: center;
  font-style: italic;
  font-size: smaller;
  text-indent: 0;
  border: thin silver solid;
  margin: 0.5em;
  padding: 0.5em;
}
img.scaled {
  width: 100%;
}
