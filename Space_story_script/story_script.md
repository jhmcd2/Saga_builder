# Overall Scenario Scenario
- The UEMV Flatbed MV2987665 has just received a 50 year overhaul over Denalia, 2725.25ly from Earth Now it is being moved to Haydes (around 00lys from Earth) to finish the interiors.  The ship is crewed Trevor Orin and Princess (former queen) Cindra Vane of the SOlar Dominion (NOTE: still refining).  Orin's computer system AI itnerface Marla is in control of the vessel.  SUddenly the ship stops dead in space.  Pirates are trying to hack the systems. Turns out the ships new computer systems are not online just yet.  So they must fire up tehse systems and employw AWS cloud strategies in order to get the ship active again.
# Characters
## Playable Characters
1. Trever Orin (18): Son of one of the wealthiest people in the known galaxy.  He grew up around this technology and is very inteligent. He is pretty accessible and generally very nice, although his AI system Marla get's on his nerves. 
- Trevor performs the advanced paths, players will play advanced
2. Princess Cindra Vane (17) : From a regressive planet stuck in the early bronze age that only recenlty became aware of advanced tehcnology and the greater galaxy. This happened to occure during her own nationas push for domination of their planet, a war they lost.  She was deposed in favor of her peace lovign brother, but ended up becoming their represnetative to the nations among the stars.  It was also a nice way to save face.  She is very new to this advanced technology.
- Play the basic or tutorial routes
## NPCs
1. Mara:  Orin technologies prototype AI.  Desined to be compact while still adhereing to automation limitation rules, Mara manages the ship's systems however, she is tacted onto the main system and not directly connected. So when the ship goes down, she stays up.  She can enter a turorial mode and give help.  This is done automatically if the play is playing as Cindra. She is only scene on the screnes (her avatar) 
2. Rusty: a Rust-Worm virus, Rusty appears as a man wearing a red space shuit (think Moltar from Space Ghoast, only his suite is all red).  While serious about stealing the ship, he can ofen crack jokes, be jovial and thinks of their attempts to stop him as a challenge.  Like Mara, his avatar is only scene on screnes in the ship when playing as trevor.
# Modes
1. Easy/ Tutorial:  If the player choses Cindra they are effectilvy chosing the easy mode.  This mode eleminates the chlock and the virus. in this mode, the ship's outdated computer symply breaks down forcing Trever and Cindra to fix the ship themselves. In this scenario the ship's bridge computer which was not updated in the conversion as it will be rendered obsolete after the new systems are brougth online crashes leaving Chindra and Trevor to fix the ship.  Trevor flies the ship manually as Chindra fixes the systems
2. Advanced mode:  THis is a scenario based operation.  THe Virus kncosk out ships sysptems, and the crew must fix the system within the aloted time.  Additional features such as system failures and environmental conditions can hamper operations.  In this situation a vrus infiltrates the ship's systems and kills the or alters the main computer forcing Trevor to implement better practices to secure teh ship, isolate the virus and restore cnotnrol before the pirates come. 
# The Setting
- The United Earh Merchant Vessel (UEMV) Flatbed registered MV2987665 is a Combi passenger, cargo vessel designed cheap trnasport to the outer planets typicalluy on low profit routes.  It is a Yugo class vessel.  It has 10 decks and is 1500' long.  It was built by the Utopia Planeia Shipyards in 2956.  During the war many of these ships were commisioned to run frieght for the United Earth Nations Military.  After the war the original owner went bankrupt.  The ship was put up for sale in 3014.  It was purchase 2 months latter by a company looking to offer luxury cruises along with cargo services in the Pleiades. Intial overhaul, including nerwer engines, and control systes were done over Denalia. THe ship is now being transfered to Haydes were luxury interios will be equipped and many of her automation and networking features will be isntalled and activated.  THis is more a certification requirment than an necessity for the automation features...its just cheaper.  
## Decks
## Deck 1
- Flying bridge and main naviational stations, radio equipment and Computer control interface.
- Captains Quarters
- Bridge computer
## Deck 2
- Officers rest, Flyign bridge Life support
- Elevator controls
## Deck 3
- Recreation deck Overhead
- Shuttle bay overhead
- Lifeboats for bridge
## Deck 4
- Recreation deck, new pool, cafe and promenaude
- Shuttle pay for passenger transferes
- Shops
## Deck 5
- Primary life support center and support
- Back up generators
- Passenger staterooms/ min restraraunt
## Deck 6
- Main shuttle bay, shuttl sotrage for shuttles
- Escape pods and muster stations
- Main restaraunt Entertainment venues
- Hotel and eintertainment crew quarters
- Primary Gangways
- Buisness Center and main safe
## Deck 7
- Main eigneering with neutronic power core
- Passenger cabins
- Main computer core and control center
- security center
- Medical bay
## Deck 8
- Crew Quarters
- Crew recreation facilityes
- Crew Mess
- Waste water extration and processing
- Backup computer core
- Envrionmental controls
## Deck 9
- Engienering systems Cargo Bays 1,2 and 3
- Cargo bay 4 and 5 upper bays
- back up gneerators
- VTOL engines upper stack
- Fuel tanks
## Deck 10
- Landing legs, VTOL engiens lower stack
- Radiation shield emitters 
- Cargo bays 4 and 5 main floor
- Fuel pods. 
## Not Listed due to exterior mounting
- Fusion engines for Sub Light speeds
- FTL engines
# Ship Systems
- The ship is a mixture of smaller comptuers which patch into a main computer via an onboard network.  While the comptuer on the back of the bridge is enough to operate the ship in DIRECT MODE, it is preferable to operate the ship in NORMAL MODE
    - NORMAL MODE: THis is a fully automated mode that uses data from all systems to automatically adjust everything from life, and life support to hwo much water is availible in the toielts depending on a variety of factors includign journey lenght, fuel levels, and radiation ocncerns
    - DIRECT MODE: Requires all ssytems to be managed by direct ni put with no computer managment.  The computer core on the bridge can operate the ship in direct mode however this is one step ahead of working each system directly through their computer (Think the Defiant in Star Trek DS9: For the Uniform)
## Ship's systems
- NOTE Each one of these systems hsa its own computer
1. Sublight drive engines controled from main engineering
2. FTL drive, controlled from main engineering 
3. Artifical Gravity  and Dampening systems, controled in the envrionmental systems
4. Water scrubers and Atompsheric processors, controler in environmetnal systems
5. Radiation shield, controler in the raditioan shield controls
6. Navigational and Communication Systems NAVCOMM: Controled from the Bridge
7. Buisness Systems: Controled from teh Buisness Office
8. Main Computer network interface: Main comptuer control room.  
# How to play 
- Characters must proceed around the ship, porvision EC2 isntances for all system, hook them up to the proper subnets and give them limited IP access This will require also using VPC, Buisness rules, provisioning, instance sizing , VPC, Subnets and EKS and EFS sizing. 
- Each system will need its oown EC2 instance, 

