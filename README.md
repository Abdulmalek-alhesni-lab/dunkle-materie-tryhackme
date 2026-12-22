# TryHackMe | Dunkle Materie Write-Up

<img width="256" height="256" alt="image" src="https://github.com/user-attachments/assets/444e5f2c-f63d-4266-bf93-ba89faaa04f9" />

## Intro

This TryHackMe room is rated medium difficulty, awarding 300 points upon full completion. We are given access to a virtual machine and two analysis artifacts: a **Procmon CSV logfile&#x20;**&#x61;nd a **PCAP file** containing captured network traffic.

## [Dunkle Materie](https://tryhackme.com/room/dunklematerieptxc9?source=post_page-----b37cbb0860c0------------------------------------------)

### [Investigate the ransomware attack using ProcDOT.](https://tryhackme.com/room/dunklematerieptxc9?source=post_page-----b37cbb0860c0------------------------------------------)

[tryhackme.com](https://tryhackme.com/room/dunklematerieptxc9?source=post_page-----b37cbb0860c0------------------------------------------)

The room relies heavily on ProcDOT, a visualization tool designed to correlate process activity, file system operations, registry changes, and network traffic into an interactive graph. Throughout this lab, we will use the ProcDOT application provided with the VM to load and correlate both data sources, analyze the resulting graphs, and piece together the malware’s behavior step by step.

Also, the following documentation proved to be useful: [https://www.procdot.com/onlinedocumentation.htm](https://www.procdot.com/onlinedocumentation.htm)

### Scenario

*Investigate the ransomware attack using ProcDOT*.

The firewall alerted the Security Operations Center that one of the machines at the Sales department, which stores all the customers’ data, contacted the malicious domains over the network. When the Security Analysts looked closely, the data sent to the domains contained suspicious base64-encoded strings. The Analysts involved the Incident Response team in pulling the Process Monitor and network traffic data to determine if the host is infected. But once they got on the machine, they knew it was a ransomware attack by looking at the wallpaper and reading the ransomware note.

Can you find more evidence of compromise on the host and what ransomware was involved in the attack?

## Tasks

### Task 1

*Provide the two PIDs spawned from the malicious executable. (In the order as they appear in the analysis tool)*

First, let’s load up our file to ProcDOT from the ‘Monitoring Logs’ section, then, in ‘Render Configuration’, click the three dots(…) and wait for the file analysis to finish. We will be greeted with a new window. Looking at it, nothing seems weird, until we see one of the processes with name **exploreer.exe**. That is suspicious, as **explorer.exe&#x20;**&#x69;s a core Windows process. for By searching it’s name, we find 2 processes:
<img width="1100" height="699" alt="image" src="https://github.com/user-attachments/assets/66a7de17-6903-4590-9ada-304cc402a6ee" />

The wanna-be explorer.exe Process

You can see process PIDs listed as well.

***Answer: 8644,7128***

### Task 2

*Provide the full path where the ransomware initially got executed? (Include the full path in your answer)*

My thinking was, that for the process creation, the executable file must be initiated. So, another process must start it before, right? Let’s select the process with PID 4: System, and click refresh.

<img width="294" height="724" alt="image" src="https://github.com/user-attachments/assets/eedf2c03-4157-4695-bfb6-fcc4d01ae72f" />

Woah, this looks scary

Let’s search for explorer.exe. We can use the shortcut CTRL+F. We can see some results highlighted, but I think it is best to zoom in, and see what’s what. Unfortunately, the (+) or (-) keys do not work in the provided VM, so we need to manually zoom in from ‘View > Graph > Zoom in’. Zooming in, we see a separate red cell.

<img width="1100" height="662" alt="image" src="https://github.com/user-attachments/assets/6b4f98ba-dcb8-4231-8e92-358e4a739bb8" />

We found the answer to the question.

***Answer: c:\users\sales\appdata\local\temp\exploreer.exe***

### Task 3

*This ransomware transfers the information about the compromised system and the encryption results to two domains over HTTP POST. What are the two C2 domains? (no space in the answer)*

Skimming through the documentation, it seems that URLs and domains are usually encapsulated in blue cells. We can see many of them, but we specifically need the ones, that were initiated by the process in question. Literally just a bit left on the graph we can see some interesting ones, pointing to PID 7128:

<img width="1100" height="658" alt="image" src="https://github.com/user-attachments/assets/d013a3f2-36c6-4e2d-9e1b-d4be0f84a4f5" />


There are AT LEAST 3 URLs associated with the process

Now, I don’t think that I would view cisco.com as a C2 domain, that leaves us with the other 2: mojobiden.com and paymenthacks.com. Just to make sure, let’s feed them to VirusTotal. For both of them, looking in details, they confirm our suspicion.

***Answer: mojobiden.com,paymenthacks.com***

### Task 4

*What are the IPs of the malicious domains? (no space in the answer)*

We literally can see the IPs on the cells.

<img width="383" height="279" alt="image" src="https://github.com/user-attachments/assets/65432216-2e61-4fb9-8827-4441f3f9954a" />


Pretty visible, huh?

***Answer: 146.112.61.108,206.188.197.206***

[Join at 30% off](https://medium.com/plans/member?source=promotion_paragraph---post_body_banner_worth_your_time_blue--b37cbb0860c0------------------------------------------)

### Task 5

*Provide the user-agent used to transfer the encrypted data to the C2 channel.*

The user agent is not visible directly in ProcDOT, but we can still obtain it by opening the URL in Wireshark or by following th&#x65;**&#x20;**&#x54;CP stream. Since ProcDOT’s built-in TCP stream view is somewhat unreliable, it is better to open the traffic in Wireshark by right-clicking on the relevant cell and selecting “Open Packets in Wireshark.”

Let’s do this for **paymenthacks.com**.

We know, from the previous question, that the request was POST. so let’s apply a filter: **http.request.method==”POST”**.

<img width="1100" height="128" alt="image" src="https://github.com/user-attachments/assets/b2d6e2c4-1bde-4e2c-bbfb-2a2dd205914c" />


Gives us nothing

Now let’s look at the second domain, which gives us results. Follow TCP Stream.

<img width="1100" height="698" alt="image" src="https://github.com/user-attachments/assets/4fd3b0ec-340f-489e-80e3-26eb72dc7b30" />


User-Agent is visible.

***Answer: Firefox/89.0***

### Task 6

*Provide the cloud security service that blocked the malicious domain.*

Remember about cisco.com and why it appeared in the graph? Well, the question itself gives us a hint. Looking at the same screen and scrolling it down, we can see that Cisco Umbrella has blocked the malicious domain with HTTP response status code 403: Forbidden

<img width="829" height="491" alt="image" src="https://github.com/user-attachments/assets/30760a81-7abf-48a8-bb4e-db6d371560f4" />


***Answer: Cisco Umbrella***

### Task 8

*Find the PID (Process ID) of the process which attempted to change the background wallpaper on the victim’s machine.*

Searching for “wallpaper” keyword on the current graph did not give me any results. Another thing to remember is, that per user, Wallpaper settings are stored under windows registry `HKEY_CURRENT_USER\Control Panel\Desktop`. Let’s change the render configuration to PID 7128: exploreer.exe, to see what it has initiated. Click refresh again. Quickly searching for “wallpaper” gives us it’s results.

<img width="1100" height="401" alt="image" src="https://github.com/user-attachments/assets/0573e83f-bd8f-4710-82b7-f5faee858adb" />

The Registry keys are a bit off tho what I wrote a bit earlier, but doesn’t matter

We can see, that this process attempted changing the background wallpaper on the victim’s machine.

***Answer: 4892***

### Task 7

*Provide the name of the bitmap that the ransomware set up as a desktop wallpaper.*

I answered the question 8 earlier then 7, because we first find the registry entries and the process ID, and that’s what is visible immediately. However, to answer the current question, we need to right click on the first registry cell > Details, and on ‘Data’ key, click ‘View’ for the value

<img width="1100" height="262" alt="image" src="https://github.com/user-attachments/assets/84a9c83e-b246-4955-bc70-af395f043c62" />


We can see the name of the bitmap here.

***Answer: ley9kpi9r.bmp***

### Task 9

*The ransomware mounted a drive and assigned it the letter. Provide the registry key path to the mounted drive, including the drive letter.*

The same process, with PID 4892 also has changed another registry value, mounting a drive and assigning it the letter Z:, and we can see it on the graph right below the wallpaper registry cells.

<img width="771" height="272" alt="image" src="https://github.com/user-attachments/assets/811d6347-a42f-4f84-b7d4-515967658425" />


One of 4 registries, that answers this question

***Answer: HKLM\SYSTEM\MountedDevices\DosDevices\Z:***

### Task 10

*Now you have collected some IOCs from this investigation. Provide the name of the ransomware used in the attack. (external research required)*

A bit earlier we searched for the domains externally on VirusTotal anyway, and my eyes caught something interesting, associated with the domains under details, where google results are also showing up. In each one of them, paymenthacks.com is mentioned. Opening up the first search result, we are directed to this website: [https://www.group-ib.com/blog/blackmatter-ransomware/](https://www.group-ib.com/blog/blackmatter-ransomware/). Just to make sure, we search for the domain on the page, and indeed, it is the one:

<img width="1076" height="319" alt="image" src="https://github.com/user-attachments/assets/40c3095f-0cc1-412e-998c-610053317dc4" />


***Answer: Blackmatter Ransomware***

Overall, this room significantly improved my research and analysis skills and introduced me to a powerful cybersecurity tool. ProcDOT is something I will definitely keep in my arsenal for future investigations.

Keep an eye on my github as well:

## Original Source and Attribution

Original Author: Jigit

Original Documentation: https://medium.com/@Dzhigit/tryhackme-dunkle-materie-write-up-b37cbb0860c0

## Attribution

A huge credit to Jigit for creating the original documentation featured in this repository!

I have completed this learning path myself and am sharing these materials here as evidence of my course completion and to track my personal learning journey.

Thanks for reading.
