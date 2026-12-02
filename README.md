# [Last Caravan]

## Game Overview
This game is about the journey of a caravan that need to reach its destination, to reach the destination the caravan need to pass through 5 different journey where each of them cost supplies and morale of the caravan. The goal for player is to pick a proper choice for each events encountered by the caravan group and to reach the last journey without depleting the supplies or morale of the caravan.

## How to Run
- Locate Build folder
- Extract Last Caravan.zip
- Locate Last-Caravan.exe
- Run the executable

- Engine & version used: Unity 6000.0.75f1
- Build location:[(https://github.com/makuroo/BumiTest/tree/main/Build)]

## Technical Decisions
1. Game flow 
  The game flow is handled by Run State and Run controller where run state is a pure C# class store run related data and Run controller purpose is to control the run. In RunState you could also find RunPhase enum and EndRunTrigger enum, RunPhase enum is used to transition between phase with state machine style as RunEndEnum is used to get info on what end the run.

2. Gameplay Events & Stage Data
   Gameplay Events & StageData are create by using EventSO that contain the event/stage data like name, desc, and choices including its effects. This would help designer to create events/stage more easily and tweaking the data simpler which help scale the project.

3. Effects
   Effects for event choice or stage effects are created using modular system that utilizing strategy pattern. Effects have a superclass that only contain behavior like apply effect and remove effect which then each concrete effect would inherit from and each concrete effect will have their own implementation of apply and remove. This design help with creating complex effect and also make it easier to swap by designer 
   

## What I Would Do With More Time
Features:
- Audio
- Polish stage & UI
- Proper parallax
- Proper move animation
- Meta Progerssion
- Save system

Fix:
- Effect system 
- proper stage generation

## Known Issues
- No audio
- No warning on supply low
- Duplicate stage
