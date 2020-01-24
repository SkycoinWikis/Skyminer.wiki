![Skyminer](../../Images/blob/master/headers/skyminer.png?raw=true)
[**HOME**](../../SkycoinProject/wiki) » [**HARDWARE**](../../SkycoinProject/wiki/hardware) » [**SKYMINER**](./) » **SETUP GUIDE**

> The Links are not updated **TODO**

# Official Skyminer Welcoming

<div align="center">
<em> This guide contains all of the necessary information to assemble, register and operate your official skyminer. This guide is written under the assumption of no previous knowledge or technical experience.</em>
</div>

#### Table of Contents
* [Introduction](#introduction)
* [Assembly](#assembly)
* [Software](#software)
* [Registration](#registration)
* [Operating Instructions](#operating-instructions)
* [Troubleshooting](#troubleshooting)
* [Appendix](#appendix)

***

## Introduction
<br>
<div align="center">
<b> We are happy to welcome you on board the Skyfleet, please read this guide thoroughly to not miss out on any important information.</b>
</div> 
<br>
Building, operating and maintaining a Skyminer will demand a certain amount of your time and dedication. Our dedicated team of software and hardware engineers are on hand to support you through this process.

The support team can be contacted by:
* Joining the _exclusive official miner channel_. Details of this can be found in your Skyminer welcome email.
* Using the [support form](https://store.skycoin.com/pages/support)

<br>
<div align="center">
<p>
<b>Each section of this guide highlights how to contact the support team.</br>
It's highlighted in bold and begins with <em>Contact support</em></b>
</p>
</div>
<br>

We also encourage you to join our great community on Telegram:
* Public [Skycoin channel](https://t.me/Skycoin)
* Public [Skywire channel](https://t.me/skywire)
* [Skywire PSA channel](https://t.me/SkywirePSA)

**The steps you're about to follow are:**
1. Understanding the Skywire testnet rules and requirements to qualify and earn rewards.
2. Assemble your official Skyminer. 
3. Flashing the micro sd cards with the prepared images or installing Skywire from source.
4. Verifying the network settings of your official Skyminer.
5. Registering your public keys on the Skywire Whitelisting System.

You can find flow chart of all steps in the [appendix](#appendix).

***

## Assembly
Depending on previous experience your Skyminer can take anywhere from 2-6 hours to assemble.
<div align="center">
<p>
<b><u>Contact support</u> via the <a href"https://store.skycoin.com/pages/support">support form</a> if you need some advice or anything is missing in your package.</b>
</p>
</div>
You can find a comprehensive assembly manual by following <a href="https://downloads.skycoin.com/skywire/Skywire_Miner_Assembly_Manual_2_1.pdf"> this link</a> or at <a href="https://www.skycoin.com/downloads/#skywire">skycoin.com/downloads</a>

#### Visual Information
* Please check out [this guide](./Wiring) if you need pictures of the wiring aspects. 
* Please check out [the official Skyminer assembly video](https://www.youtube.com/watch?v=22ytucw2A4k).
***

## Software
Depending on your experience / technical know-how you can:
* Use the [prepared images](https://github.com/SkycoinProject/skywire#download-system-images)
    * You need to [upgrade the OS](https://linuxconfig.org/how-to-upgrade-debian-8-jessie-to-debian-9-stretch) of the prepared images    
    * Please note that we currently working on our custom images called '[Skybian] (https://github.com/SkycoinProject/skybian)' that will be used along with our custom flashing tool '[Skyflash] (https://github.com/SkycoinProject/skyflash/tree/develop)'. Until they are ready, please use the 
      [one time upgrade script] (https://github.com/SkycoinProject/skywire/tree/master/static/script/upgrade) to
      get to the new Skywire user interface (UI).
    
* Install Skywire from [source] (https://github.com/SkycoinProject/skywire/wiki/Skyminer-Skywire-installation-guide#installation-from-source). This option requires previous technical experience but will give you a better understanding of how your official Skyminer is configured.

The [software installation guide](./Skywire-installation) will help you to perform either of the two steps. 

<div align="center">
<p>
<b>Contact support if you need help with any of these two steps.</b>
</p>
</div>

***

## Registration
The [Skywire Whitelisting System] (https://whitelist.skycoin.com) ([get to the guide] (https://github.com/SkycoinProject/skywire/wiki/Skywire-Whitelisting-System)) allows you to manage and maintain your Skyminer registration. Within this system, you can manage:
* The associated public keys of your boards
* Your Skycoin reward address
* As well as submitting new DIY applications (please note these must comply with our [testnet rules] (https://github.com/SkycoinProject/skywire/blob/master/testnet_rules.md))

By purchasing an official Skyminer you will have received an automated welcome email. Please follow these instructions to complete your registration.

### Password & Data Submission
Please complete the following:
1) Setup your own password
2) Confirm your account
3) Enter your public Skyminer keys and the Skycoin wallet address you wish to receive the rewards.

#### 1) Setup your own password
Please visit [auth.skycoin.com](https://auth.skycoin.com) to create your personal password. If you receive an error saying that the personal access token expired, simply request a new one by clicking on *Forgot your password?*. 

#### 2) Confirm your account
Next, visit [auth.skycoin.com](https://auth.skycoin.com) and click the confirm account button. You will receive an account verification email, click the link to authorize your account.
Please check out this 

#### 3) Enter your Skyminer public keys and Skycoin wallet address
After you confirmed your account visit [whitelist.skycoin.com](https://whitelist.skycoin.com) to access the Skywire Whitelisting System.

* Please follow these steps to add a Skycoin wallet reward address to your account:
   * [https://github.com/SkycoinProject/skywire/wiki/Skywire-Whitelisting-System#add-skycoin-wallet-reward-address] (https://github.com/SkycoinProject/skywire/wiki/Skywire-Whitelisting-System#add-skycoin-wallet-reward-address)

* Please follow these steps to register your public keys. **Do not open submit an application form, official Skyminers do not have to be approved for the whitelist**:
   * [https://github.com/SkycoinProject/skywire/wiki/Skywire-Whitelisting-System#modify-public-keys] (https://github.com/SkycoinProject/skywire/wiki/Skywire-Whitelisting-System#modify-public-keys
)
   * You will find an official Skyminer already registered under your account, simply enter your public keys and click on <code>SUBMIT</code>


<br>
<div align="center">
<em>If you have less than 8 public keys because you received DOA components, simply submit as many public keys as you have at the time and update the keys once you received your replacement.
Don't forget to request your replacement from the support!</em>
</div>
<br>

Once you pasted all of your public keys press 'Submit' and your public keys are stored. Refresh the page to double check your information is correct.


<br>
<div align="center">
<p>
<b>Contact support via the <a href="https://store.skycoin.com/pages/support">support form if you need replacements or help to perform any of the steps!</a> </b>
</p>
</div>


## Operating Instructions
Now that you performed all of the previous steps the only task that's left is to _keep your nodes online_ to meet [the reward requirements] (https://github.com/SkycoinProject/skywire/blob/master/testnet_rules.md#facts).

Please check out [the Online Status Verification User Guide] (https://github.com/SkycoinProject/skywire/wiki/Online-Status-Verification-User-Guide) to verify that your nodes are online if you haven't done that already. 

<div align="center"> 
<b>You are responsible for keeping your nodes online but never hesitate to ask for support if you have any issues!</b>
</div>

***

## Troubleshooting 
This section will help you with a few common issues.

### Dead On Arrival 
If you have received DOA orange pi prime boards, because they can't be accessed via SSH and/or are not showing up in the manager web interface, please perform the following troubleshooting steps:
* reboot the router
* reboot the manager
* reboot the board(s) in question

<div align="center">
<b>Don't operate on live equipment. Always make sure the devices are turned off before you touch them. Follow the safety precautions from the <a href="https://downloads.skycoin.com/skywire/Skywire_Miner_Assembly_Manual_2_1.pdf">assembly guide</a></b>
</div>

If that doesn't help, try:
* [to reset the router](./Networking-guide-(-official-router-)#resetting-the-router)
* turn off the board(s) in question
* exchange the micro sd cards with a working board (which must be turned off before extracting the micro sd card)
* exchange the power supply with a working board
* exchange the LAN cables with a working board
* switch the LAN port on the router with a working port
* measure the output voltage of the power switching unit (PSU):
    * the voltage should be at min. 5.0 V. Do not go above 5.3 V in any case.
    * increase the voltage in 0.1 V steps and check if the board is turning on after each increase
    

<div align="center">
<p>
<b>Contact support via the <a href="https://store.skycoin.com/pages/support">support form to request replacements of your faulty components!</a></b>
</p>
</div>

### Networking Issues
In case you are experiencing any networking issues that cannot be resolved, please check out this section of the [networking guide](./Networking-guide-(-official-router-)#troubleshooting). If your issue is not covered there or you need additional help, please contact support via the [support form](https://store.skycoin.com/pages/support) or, preferably, on Telegram in the dedicated official Skyminer chat.

***

## Appendix
The links shown in the following chart are as follows:
- Skywire wiki: https://github.com/SkycoinProject/skywire/wiki
- Skywire testnet rules: https://github.com/SkycoinProject/skywire/blob/master/testnet_rules.md
- Assembly guide: https://downloads.skycoin.net/skywire/Skywire_Miner_Assembly_Manual_2_2.pdf or at the bottom of 
https://skycoin.net/downloads
- Installation guide: https://github.com/SkycoinProject/skywire/wiki/Skyminer-Skywire-installation-guide#prepared-images
- Networking guide: https://github.com/SkycoinProject/skywire/wiki/Networking-guide-for-the-official-router
- OS upgrade guide: https://linuxconfig.org/how-to-upgrade-debian-8-jessie-to-debian-9-stretch
- One-time upgrade script: https://github.com/SkycoinProject/skywire/tree/master/static/script/upgrade
- Online status verification user guide: https://github.com/SkycoinProject/skywire/wiki/Online-Status-Verification-User-Guide
- Official Skyminer Guide (it's this guide): https://github.com/SkycoinProject/skywire/wiki/Skyminer-Official-Guide#registration
- Skywire Whitelisting System User Guide: https://github.com/SkycoinProject/skywire/wiki/Skywire-Whitelisting-System
<br>

![flow_chart](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/official_skyminer_welcoming/Setup_process.svg?sanitize=true)