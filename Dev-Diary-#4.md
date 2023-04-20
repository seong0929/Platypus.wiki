# Contents
* to do
* 교수님께 질문할 사항

# In Progress
- chatgpt를 통해 게임 컨셉과 씬에 대한 정리

<pre>
<code>
I want to build a game called 'Platypus' which is very similiar to 'TeamFightManager'. I will describe how the game is like by scene by scene and what the concept is like, write me UML & Overal code system for me

[Concept]
The Player's goal is Manager Sucessful team of 'Summoners' by scouting & raise good Summoners, Training them, Making good roaster, Baning 'Summon's, Selecting 'Sumoons, Selecting 'Strategy', Managing money &'Magic Crystal' of the team, to Win games.
the team of 'Summoner'(which is equivelent for the gamer in TeamFightManager) calls 'summon's(is equivlent for the charaters in TeamFightManager) for the game. For the price, Summoner give 'magic Crystal's to the summons. The number of 'magic Crystal' will be different by 'Summon', Which is depends on the 'SupplyAndDemand' and mere change of the summon's heart - It works a lot like Stock market-. and, Total limited number of crystal for the each game will be setted on specific number.
Each Summon wil have different Skill sets whose ability can be change by time (for example: Summon A's basic Damage can be 8 ->10)
Summoner has different characteristic - like defensive, agressive -

[Scenes]
1. Game Start Menu Scene
It will show these Buttons: 1. 'Start New' 2. 'Continue' 3. 'Setting' 4. 'Exit'
   1. 'StartNew': will start new game of the 'Platypus' from beginning
   2. 'Continue': will start the game that has been saved - which mean there is need of Save System
   3. 'Setting': will lead to the Setting screan -
   4. 'Exit': will close the game

2. Setting  Scene
It will show these Component: Volumn, Screen size, Language - need system for the each.


3. InGame 0 - Name things Scene: the player and Player's team

4. InGame 1- Manage&Train Scene: Before the game you need to run a sports team - These are button: 0. 'Scout Summoner'1. 'Train Summoner' 2. 'Equipment' 3. 'History of the team' 4. 'Buy' 5, 'Sponser' 6. 'Calander' 7. 'NextWeek' or 'ToTheStadium'
   0. 'Scout Summoners' : on the Scouting season - you can scout Summoners. This button will pop up a window of 'Scouting'. It will Show which Summoner is available & their ability & price.
   1. 'Train Summoner': will pop up a window of 'Training'. Player can train summoner's ablility - such as 'Attack' and 'Defense' - and 'main Character' to be more specialize to the summons
   2. 'Equipment': will pop up a window of it. Equipment can give you some boost or effect.
   3. 'History of the team' will pop up a window of it. It will show history of Matches - wins and loses.
   4. 'Buy': wil popo up a window of 'shop'. the player can buy 'Magic Crstal' and equipment by spending money.
   5. 'Sponser': will pop up a window of it. Sponser gives specific misson (example: Using summon A 12times in a season, win 5 strike)to the player - for the return, It gives money to the team. you can select sponsers befor the 'Match Season'
   6. 'Calander': will pop up a window of it. it will show what plan is a head of - there are going to be these season 1. Scouting & training season 2. pre-Match season 3. Match Season 4. Match Season - Playoff 5. Vacation 6. Training&Streaming
   7. 'NextWeek' or 'ToTheStadium': will move on the next week or goes to the game

5. InGame 2- Match
   1. Ban & Select Summons + Select Strategy: will be same as 'TeamFightManager' but will the limit of 'magic crystal's number
   2. Playing game: will be same as "TFM'
</code>
</pre>
- 질문 사항
  - 교내 캡스톤 등록 휴학생이 있어도 괜찮은 가요?
     * 교내 캡스톤디자인 등록 링크: http://capstone.seoultech.ac.kr/
     * 지원 가능 항목 관련 공지: https://capstone.seoultech.ac.kr/main/?gc=605XOAS&do=view&bwrite_id=43

# Done
- 오성혁: 공통된 소환수의 클래스, 자동 이동, Summon Scriptable Object,Enum.cs, Constant.cs, GameManager.cs
- 김다은: 스킬 및 자동전투 클래스 다이어그램

# ToDo
- 오성혁: 캐릭터 일반 공격(데미지, 체력), 캐릭터 피격 시스템
- 김다은: 홈 화면

***
# Participants
* [seong0929](https://github.com/seong0929)
* [KimDa99](https://github.com/KimDa99)

# Date
 2023.4.19