arenadata_E.bin seems to be the actual names of the duel fields, as well as some that aren't even used.

chardata_E.bin is the info for all characters in the game. This is split into 2 parts, the top half of the file is the actual data, the bottom half is the name of the characters.
First byte is the total number of characters in the game. 
After 8 bytes the actual info for each character starts, each character's info is 56 bytes long.
If you align the actual character info like this, you can see them more clearly:
![](https://i.imgur.com/Iv1yjWq.jpg)

From the image above, the first byte is the character's actual number (this is used in multiple places like the Duel Data. List of each character's number below.

4th byte is the series the character belongs to, 00-Duel Monsters, 01-GX, 02-5D's, 03-Zexal, 04-ARC-V

8th byte, 08 Column from image, is the character's challenge deck number, if its FF FF FF FF, that means they don't have one.

the OC column is the playable flag it seems, regular characters have 01, nonplayable has 00

Column 10-13 is the dlc flag, if its FF FF FF FF that means they are in the game normally. Changing the DLC characters to FF FF FF FF will make them be available normally, but also have to change their bytes in dueldata as well.

Column 18 is the arena that the Duelist Challenge takes place on. 

01 classic

02 5ds

03 zexal

04 gx

05 arc

06 blimp

07 grassy

08 barian

Column 20-21 (exact starting point of their base name below), 28-29 (ending of last letter of name and a .), and 30-31 (ending spot of their actual name as it appears in game and then 00 00 00) are pointers to the actual character names below. 


The DeckData Bin is laid out similar to the CharBin listed above with 56 bytes for each deck. First byte is the deck number, then if you copy them like the method listed above, its-
00 number

04 order? always same as 00

08- series deck is from

0c-0d signature card

10- duelist

14-17 dlc flag

18-19 start name of deck

20-21 end name and 1 .

28-29 after description and 3 00 00 00 ends with 2 00 after stop

missing-

f7 00, 
79 01,
85 01,
ba 01,


DuelData.bin is the file for the actual duels. The first 2 bytes are the exact number of the total amount of duels in the game. It's laid out the same as the character file and deck files in that the top half is the actual data, the bottom half is the name of the duel.
Each duel is 88 Bytes long, so copy from the 8th byte where the data starts and sort them by 88 lines per row.
For the columns-

04 is the series the duel takes place in,  

08 is the order of each duel in the series, 

OC-Duelist 1, 

10-Duelist 2, 

Columns 14-15 are duelist 1's deck, 

column 18-19 duelist 2's deck. 

1C is the field, 

column 28-29 starting spot for name of duel/starts right before first letter.


30-31 ending spot for name of duel/stops after last letter of name and 1 .


38-39 position for each duelist, usually will be 1 byte later, but some duelists have alternate forms (like regular Carly and Dark Signer Carly, which you need to add the name in here)


40-41 start of duel name second 


48-49 stops after 2nd duel name and 00 00 00


50-51 flavor text ends before Tip with 00 00 00


Full list of characters here-

01 Arkana

02 Bandit Keith

03 Bonz

04 Ishizu

05 Joey Wheeler

06 Mai

07 Mako

08 Pegasus

09 Odion

0A Panik

0B Rex Raptor

0C Seeker

0D Kaiba

0E Solomon

0F Strings

10 Tea

11 Tristan

12 Weevil

13 Yami Bakura

14 Yami Marik

15 Yami Yugi

16 Little Yugi

17 Adrian Gecko

18 Alexis

19 Amnael

1a Aster

1b Atticus

1c Axel

1d Bastion

1e Blair

1f Camula

20 Chazz

21 Chumley

22 Jaden

23 Jesse

24 Jim cook

25 Kagemaru

26 Marcel

27 Nightshroud

28 Sartorius

29 Sheppard

2a Syrus

2b Tania

2c Thelonius

2d Titan

2e Tyranno

2f Vellian Crowler

30 Yubel

31 Zane

32 Akiza

33 Andre

34 Antimony

35 Aporia

36 Bolt

37 Breo

38 Broder

39 Bruno

3a Carly

3b Crow

3c Devack

3d Dragan

3e Greiger

3f Halldor

40 Hunter

41 Jack

42 Jakob

43 Jean

44 Kalin

45 Lazar

46 Leo

47 Lester

48 Luna

49 Misty

4a Mr. Armstrong

4b Primo

4c Rally

4d Rex Goodwin

4e Roman

4f Sayer

50 Sherry

51 Tenzen

52 Trudge

53 Yusei

54 Zone

55 Rio

56 Alito

57 Anna

58 Astral

59 Bronk

5a Cathy

5b Dextra

5c Don1000

5d Dr. Faker

5e Dumon

5f Flip

60 Girag

61 Hart

62 Kite

63 Mizar

64 Mr. Heartland

65 Nash

66 Nelson

67 Nistro

68 Number96

69 Orbital 7

6a Quattro

6b Quinton

6c Ray

6d Reginald Kastle

6e Tori

6f Trey

70 Vector

71 Vetrix

72 Yuma

73 Zexal

74 Zexal III

75 Yuya

76 Yuto

77 Sylvio

78 Sora

79 Dipper

7a Zuzu

7b Julia

7c Gong

7d Kit

7e Infm8

7f Infn8/ Tour Guide (from my mod)

80 Mokuba

81 Shadi

82 Marin

83 Winged Kuriboh

84 Banner

85 Leo as Luna

86 Atticus Unmasked

87 Namu

88 Yami?

8a Regular Bakura

8b Regular Marik

8c Valon

8d Alister

8e Rafael

8f Dartz

90 Declan

91 Celina

92 Aura

93 Tsukikage

94 Yugo

95 Duel Chaser 227

96 shay

97 Dennis

98 Bonaparte