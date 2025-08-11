# AI NPC Arena – Concept & Setup
**Created:** 2025-08-10

## Overview
This project is a prototype combat arena where enemy NPCs use **AI decision-making** instead of pre-scripted behavior.  
The goal is to develop and test AI combat logic, dynamic conversations, and reactive strategy systems before full VR integration.

## Goals
1. Build AI NPCs that adapt to player tactics in real-time.
2. Implement dynamic conversations using AI-driven speech.
3. Test combat mechanics in a non-VR environment first.
4. Transition the system into a VR game later.

## Tools
- **Unreal Engine 5** – Game development environment.
- **Python / Node.js** – For AI backend.
- **Ollama / GPT-based Models** – For NPC decision making and dialogue.
- **ElevenLabs** – For text-to-speech NPC voices.
- **GitHub** – Version control & collaboration.

## Proposed Folder Structure

AI_NPC_Arena/
    Docs/
        concept.md
    Source/
        AI/
            behavior_trees/
            decision_system/
        Assets/
            characters/
            animations/
            maps/
    Scripts/
        dialogue_system.py
        ai_logic.py
    Config/
        settings.json

## Next Steps
- [ ] Set up Unreal Engine project with base map.
- [ ] Integrate AI decision system.
- [ ] Connect ElevenLabs for voice.
- [ ] Build first AI enemy test.
- [ ] Document test results in `/Docs`.

---
