# Current System Reference (What Exists Today)

**Purpose:** Show Opus what currently works and what doesn't

---

## What's Working ✅

### Turn Management
- Players take turns in sequence
- Turn order can reverse
- Skip player works
- Current player tracking

### Zones
- Stock (draw pile)
- Discard pile
- Player hands
- Basic zone operations (add card, remove card)

### Basic Effects
These work when hardcoded in Dart:
- `drawCards` - Draw from stock to hand
- `skipPlayer` - Skip next player
- `reverseOrder` - Reverse turn direction
- `swapHands` - Swap hands with target player
- `stealCard` - Take random card from player

### UI
- Display player hands
- Show discard pile top card
- Click cards to play
- Basic action buttons (Draw, End Turn)

---

## What's Broken/Limited ❌

### The Wild +4 Bug (Example of Current System's Limitations)

**Current JSON:**
```json
{
  "id": "wild_draw4",
  "effects": [
    {"type": "drawCards", "parameters": {"count": 4}, "challengeable": true},
    {"type": "skipPlayer", "parameters": {"count": 1}},
    {"type": "chooseColor"}
  ]
}
```

**What happens:**
1. Player 1 plays Wild +4
2. Engine draws 4 cards for Player 2 ✅
3. Engine skips to Player 3 ✅
4. Engine needs Player 1 to choose color ✅
5. BUT: Skip happened, so current player is now Player 3
6. Player 3 gets the color picker instead of Player 1 ❌

**Why it fails:**
- `skipPlayer` changes current player during effect processing
- Color choice logic uses `currentPlayer`
- No way to say "store who played this card" in JSON
- No conditional logic ("if challenged, do X, else do Y")
- Challenge UI is hardcoded in Dart, not data-driven

### Conditional Logic - Impossible

**What we need:**
```
IF player has matching color in hand:
  - Challenge is available
ELSE:
  - Challenge not available
```

**Can't express this in current JSON.**

### Multi-targeting - Impossible

**What we need for third game:**
```
FOR EACH other player:
  - Draw 2 cards
  - Lose 1 coin
```

**Can't express this in current JSON.**

### Prompts - Hardcoded

**Current approach:**
- Challenge dialog → Hardcoded in Dart UI
- Color picker → Hardcoded in Dart UI
- Target selection → Hardcoded in Dart UI

**Problem:**
- Adding new prompt type requires UI code changes
- Can't describe prompt in JSON
- Can't make prompts conditional on game state

---

## Current Code Structure

### game_engine.dart (1000+ lines)

**Key methods:**
```dart
class GameEngine {
  GameContext _context;

  // Core loop
  Future<void> playCard(String playerId, String cardId) async {
    // 1. Validate can play
    // 2. Move to discard
    // 3. Apply effects <- HARDCODED LOGIC HERE
    // 4. Check win condition
    // 5. End turn if needed
  }

  // Effect application (THE PROBLEM)
  Future<void> _applyEffect(Effect effect, String playerId) async {
    switch (effect.type) {
      case EffectType.drawCards:
        final count = effect.parameters['count'];
        _drawCardsForPlayer(context, nextPlayer, count);
        break;

      case EffectType.skipPlayer:
        _context = _context.advanceTurn();
        break;

      case EffectType.chooseColor:
        _context.setGameState('needsColorChoice', true);
        // UI will detect this and show color picker
        break;

      // ... 20 more hardcoded cases
    }
  }

  // Challenge (COMPLETELY HARDCODED)
  Future<void> challengeWildDrawFour(String challengerId) async {
    final challenged = _context.currentPlayer;
    final previousColor = _context.getGameState('previousCardColor');

    // Check if challenged player had matching color
    bool hadMatchingColor = challenged.hand.any((c) => c.color == previousColor);

    if (hadMatchingColor) {
      // Challenged player cheated - penalty
      _drawCardsForPlayer(context, challenged.id, 4);
    } else {
      // Challenge failed - challenger penalty
      _drawCardsForPlayer(context, challengerId, 6);
    }
  }
}
```

**The problem:**
Every game mechanic is a Dart method. Adding challenge to a new card requires writing Dart code.

---

## Current JSON Format

### UNO Card Example
```json
{
  "id": "red_draw2",
  "name": "Red +2",
  "color": "red",
  "value": 20,
  "effect": "draw2",
  "count": 2
}
```

**The shorthand system:**
```dart
// In game_engine.dart
List<Map<String, dynamic>> _generateEffectsFromType(String effectType) {
  switch (effectType) {
    case 'draw2':
      return [
        {'type': 'drawCards', 'parameters': {'count': 2}, 'stackable': true}
      ];
    case 'skip':
      return [
        {'type': 'skipPlayer', 'parameters': {'count': 1}}
      ];
    // ...
  }
}
```

**Limitations:**
- Only works for simple, non-conditional effects
- No way to add game-specific mechanics without code changes
- No branching logic
- No loops
- No custom prompts

---

## What Game Designers Want (But Can't Have)

### Virus: Organ Thief Card

**Desired behavior:**
1. Player plays "Organ Thief"
2. UI shows list of opponents
3. Player selects opponent
4. UI shows opponent's organs
5. Player selects organ to steal
6. If organ has virus, steal virus too
7. If organ has medicine, can't steal
8. Move organ + attachments to player's body

**Current system:**
- Can show player selection ✅
- Can't show organ selection (not in JSON) ❌
- Can't check for attachments (no attachment system) ❌
- Can't conditionally block steal based on medicine ❌

### Third Game: Store Card

**Desired behavior:**
1. Player plays "Visit Store"
2. UI shows 3 cards in store zone
3. Each card shows price in coins
4. Player can only afford cards ≤ their coin count
5. Player selects one
6. Pay coins, move card to hand
7. If store becomes empty, trigger restock

**Current system:**
- Can show cards ✅
- Can't filter by affordability (no conditional UI) ❌
- Can't subtract coins (no arithmetic in JSON) ❌
- Can't trigger restock event (no event system) ❌

---

## Models (Already Exist, Can Reuse)

### GameContext
```dart
@freezed
class GameContext with _$GameContext {
  const factory GameContext({
    required List<Player> players,
    required int currentPlayerIndex,
    required Map<String, Zone> zones,
    required Map<String, dynamic> gameState,
    required List<String> log,
  }) = _GameContext;
}
```

### Player
```dart
@freezed
class Player with _$Player {
  const factory Player({
    required String id,
    required String name,
    required List<Card> hand,
    @Default(0) int score,
  }) = _Player;
}
```

### Card
```dart
@freezed
class Card with _$Card {
  const factory Card({
    required String id,
    required String name,
    required String color,
    required int value,
    String? suit,
    String? cardType,
    @Default([]) List<Map<String, dynamic>> effects,
  }) = _Card;
}
```

**Note:** These are **Freezed** immutable classes. All modifications return new instances.

---

## Key Takeaways for Opus

1. **State management works** - GameContext is solid
2. **Effect execution is the problem** - It's all hardcoded
3. **Conditional logic doesn't exist** - Can't branch in JSON
4. **Prompts are hardcoded** - Can't define in JSON
5. **Events don't exist** - Can't hook into game lifecycle
6. **Async is critical** - Prompts wait for user input

**Your job:** Design a system where ALL of the hardcoded logic in `_applyEffect` and `challengeWildDrawFour` can be expressed in JSON and executed by an interpreter.

---

## Example of What Success Looks Like

### Before (Hardcoded)
```dart
// In game_engine.dart
case EffectType.drawCards:
  if (effect.challengeable) {
    _showChallengeDialog();
    await _waitForChallengeResponse();
    // ... more hardcoded logic
  }
  _drawCards(nextPlayer, count);
  break;
```

### After (JSON-Driven)
```json
{
  "action": "conditional",
  "condition": {
    "type": "and",
    "conditions": [
      {"type": "stateEquals", "key": "challengeable", "value": true},
      {"type": "playerHasCard", "player": "current", "filter": {"color": "{{previousColor}}"}}
    ]
  },
  "onTrue": [
    {
      "action": "prompt",
      "target": "nextPlayer",
      "promptType": "choice",
      "options": [
        {"label": "Challenge", "actions": [...]},
        {"label": "Accept", "actions": [...]}
      ]
    }
  ],
  "onFalse": [
    {"action": "drawCards", "target": "nextPlayer", "count": 4}
  ]
}
```

**No Dart code changes needed for new cards/mechanics.**

---

That's the current state. Design the future. 🚀
