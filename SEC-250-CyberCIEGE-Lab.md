# Introduction

In this lab, I will be using CyberCIEGE to simulate real-world scenarios that highlight different aspects of security management and risk tradeoffs.

* Objectives:
    * Describe how security controls affect user satisfaction, cost, and risk.
    * Apply both physical and technical safeguards to protect systems.
    * Explore layered defense strategies in more complex environments.
    * Recognize the importance of patch management and timely updates.
    * Analyze policy-driven access control decisions and their tradeoffs.
    * Relate game-based decisions to real-world cybersecurity principles.

# Part 1: Introduction Scenario

## Responses to guiding questions
* What is the main security risk highlighted in this scenario?
    * I figured out that employees and people are the main risk. Without training or proper security controls, they kept opening email attachments that turned out to be malicious, they downloaded software that was malicious, and one person kept messing with someone else's computer when they were away. I also noted that physical security are also important, otherwise random people could come in and take whatever is in the office.
* How did your spending decisions affect both security and usability?
    * I realized that my spending decisions had a major impact on security and usability. Without spending anything to harden my systems and adding locks to my office doors, employees ran the risk of not understanding security policies and random people came in and stole my property.
* Which element of the CIA triad did you most struggle to balance?
    * I think the one I struggled with the most is availability in the beginning since both my workstations got stolen before I had the chance to implement physical security. I feel like the play/pause button does a good job of representing planning and securing your infrastructure before going live.

## Notes

<img width="1028" height="794" alt="image" src="https://github.com/user-attachments/assets/a05e7c2f-2883-4021-8630-dea58a132774" />

* Looks like this scenario has three phases, so paying attention to the objectives tab is important so I know when I'm moving on. 

<img width="341" height="94" alt="image" src="https://github.com/user-attachments/assets/22ee031d-b7ba-4733-8d07-582fdfe1eb89" />

* It also looks like I can pause this game to have time to make adjustments to my office without having to worry about something going wrong as quickly.
>[!NOTE]
>Turns out it pauses when you're not on the office tab as well.

<img width="1028" height="794" alt="image" src="https://github.com/user-attachments/assets/39bae0f3-03fe-4914-805e-9513c58845e2" />

* I finished my objectives for my first phase, and it looks like I'm now able to view what needs to be done for phase 2. I'm gonna see if I can do that before beginning the simulation.

<img width="1028" height="786" alt="image" src="https://github.com/user-attachments/assets/56d2a032-71db-4084-8b56-ea6623553238" />

* Turns out I was able to do that, and I was able to pause the simulation to change things before continuing. That gave me more time to figure out what needed to be done to secure the office in the simulation.



# Part 2: Physical Security Scenario

From the title, physical security is going to be the main topic here.

## Responses to guiding questions
* Which physical controls did you implement, and why?
    * I started with a guard, a card reader, and a hand scanner because I figured each measure covered what someone has, who someone was (with biometric scanners), and a guard that knows who's supposed to be let into the site. For Top Secret, I gave a singular room its own guard, its own hand and card scanner, entry log, and an alarm for unauthorized entry.
* Did any attacks succeed against your setup? If so, what failed?
    * From the looks of it, no attacks worked against my setup. Having MFA kept people from easily accessing my site and information was kept within authorized users.
* How do these physical controls mirror real-world security measures in offices or data centers?
    * These physical controls in this game feels extreme, but it shows how effective they can be from preventing unauthorized access in sites where insiders could be a threat to the company.

## Notes

<img width="1028" height="786" alt="image" src="https://github.com/user-attachments/assets/b5472142-3c6c-49ac-a085-a6a61623a63f" />

* Looks like there's only 2 phases in this scenario, maybe it'll be shorter?

<img width="301" height="517" alt="image" src="https://github.com/user-attachments/assets/16680907-c362-4966-abcc-63763b4caa21" />

* It looks like physical security is measured with a number, different security controls have different scores.

<img width="1028" height="786" alt="image" src="https://github.com/user-attachments/assets/b81dcdc1-166e-4d54-a183-6978e15d9d0a" />

* I was able to finish this scenario as well. MFA, alarms, and guards worked really well.

# Part 3: Tireply Scenario

According to the lab, this scenario focuses on defense in depth.

## Responses to guiding questions
* Which combination of security controls did you find most effective?
    * I feel that a good combination of physical and network security helped prevent unauthorized access. At one point I figured that one of the users didn't need access to the internet to work on a valuable asset, so I just cut them from it altogether.
* Did you encounter insider misuse, and if so, how did you respond?
    * 
* What does this scenario teach you about the importance of layered security?
    * 

## Notes

<img width="409" height="379" alt="image" src="https://github.com/user-attachments/assets/b4fe5c46-5ba4-49f6-8abe-6f7ad4393c63" />

* I wasn't expecting that to work, but I'm glad it did.

<img width="1028" height="794" alt="image" src="https://github.com/user-attachments/assets/bf405592-e366-4003-ba8e-cb0b5399d0a4" />

* This lab felt easier, probably because I now understand how to navigate the menus to implement security controls.

# Part 4: Patches Scenario

...gulp

## Responses to guiding questions
* What risks did unpatched systems create in this scenario?
    * The unpatched systems made it really easy to exploit vulnerabilities on the web server on the site.
* How did your patching strategy affect user satisfaction?
    * Users started complaining about how they needed patches and updates, but after putting them through end user training they understood.
* What real-world lessons about patch management can you take from this scenario?
    * Most users might need to be taught why they need to update their systems regularly. It's also a good idea to test updates and patches before deploying them to production hardware to make sure that your infrastructure is running smoothly.

## Notes

<img width="409" height="379" alt="image" src="https://github.com/user-attachments/assets/8243ca45-1cc8-40b0-9780-a058d3e26fa9" />

* I feel like this won't be as easy as patching, will it?

<img width="1028" height="786" alt="image" src="https://github.com/user-attachments/assets/393ba5de-dbe1-4109-90a4-5f7948a217a7" />

* That wasn't as bad as I thought, though I have a feeling it will take more than a little extra training to make sure end users regularly update.

# Part 5: PCA Scenario

## Responses to guiding questions
* Which access policies were most effective in balancing confidentiality and usability?
    * I think setting up the DMZ was the most effective because it gave access to public resources without risking the confidentiality of internal resources.
* Did enforcing stricter policies cause productivity or satisfaction issues?
    * Enforcing stricter policies caused issues for both when I was trying to set it up because I kept accidentally restricting someone from accessing a resource they needed to do their job until I reconfigured it right. Watching them slap their workstation and tell me what the problem was kind of funny, but I know that end users aren't always going to be this useful in troubleshooting.
* How does this scenario connect to the principle of least privilege in real organizations?
    * This scenario definitely covers the balance we as professionals will have to make to ensure productivity and security for our clients when we're trying to harden our infrastructure.

## Notes

<img width="1028" height="786" alt="image" src="https://github.com/user-attachments/assets/d925fe12-fb48-4c02-b787-ddd2fe3dc684" />

* That took too long to figure out, but I finally got a DMZ set up to keep people from accessing the internal network's email server.

<img width="1241" height="985" alt="image" src="https://github.com/user-attachments/assets/9b03923e-0494-4450-8f85-05ac42e7e0f7" />

* I also found this helpful CyberCIEGE Encyclopedia by pressing F1.

<img width="1041" height="885" alt="image" src="https://github.com/user-attachments/assets/f55396ec-e1cb-43db-9939-e592a93771a9" />

* I took the same logic with the proxy email server to add a public-facing webserver on the DMZ network.

<img width="1028" height="794" alt="image" src="https://github.com/user-attachments/assets/f3434b41-d3a7-4fbb-97ca-9e6f109b8c12" />

* I guess the scenario was supposed to be about setting up a DMZ to balance confidentiality and productivity.