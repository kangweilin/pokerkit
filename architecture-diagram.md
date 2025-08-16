# PokerKit Architecture Diagram

This Mermaid class diagram shows the architecture and relationships between key components in the PokerKit library.

```mermaid
classDiagram
    %% Core abstractions
    class Poker {
        <<abstract>>
        +deck: Deck
        +hand_types: tuple[Hand]
        +betting_structure: BettingStructure
        +automations: tuple[Automation]
        +streets: tuple[Street]
        +create_state()
    }
    
    class Hand {
        <<abstract>>
        +lookup: Lookup
        +low: bool
        +from_game(hole, board)
        +from_game_or_none()
    }
    
    class State {
        +stacks: list[int]
        +mode: Mode
        +deal_hole()
        +deal_board()
        +bet()
        +fold()
        +check_or_call()
    }
    
    class Lookup {
        <<abstract>>
        +evaluate(cards)
        +label(entry)
    }
    
    %% Specific game implementations
    class NoLimitTexasHoldem {
        +betting_structure: NO_LIMIT
        +hand_types: [StandardHighHand]
    }
    
    class FixedLimitTexasHoldem {
        +betting_structure: FIXED_LIMIT
        +hand_types: [StandardHighHand]
    }
    
    class PotLimitOmahaHoldem {
        +betting_structure: POT_LIMIT
        +hand_types: [OmahaHoldemHand]
    }
    
    class FixedLimitBadugi {
        +betting_structure: FIXED_LIMIT
        +hand_types: [BadugiHand]
    }
    
    %% Hand implementations
    class StandardHighHand {
        +lookup: StandardLookup
        +low: false
    }
    
    class OmahaHoldemHand {
        +lookup: StandardLookup
        +low: false
    }
    
    class BadugiHand {
        +lookup: BadugiLookup
        +low: true
    }
    
    class ShortDeckHoldemHand {
        +lookup: ShortDeckHoldemLookup
        +low: false
    }
    
    %% Lookup implementations
    class StandardLookup {
        +evaluate(cards)
        +label(entry)
    }
    
    class BadugiLookup {
        +evaluate(cards)
        +label(entry)
    }
    
    class ShortDeckHoldemLookup {
        +evaluate(cards)
        +label(entry)
    }
    
    %% Utility classes
    class Card {
        +rank: Rank
        +suit: Suit
        +parse()
    }
    
    class Deck {
        +cards: list[Card]
        +shuffle()
        +deal()
    }
    
    class Entry {
        +index: int
        +label: Label
    }
    
    %% Analysis module
    class Statistics {
        +calculate_equities()
        +calculate_hand_strength()
        +calculate_icm()
    }
    
    %% Notation module
    class HandHistory {
        +variant: str
        +actions: list
        +starting_stacks: list[int]
        +parse()
    }
    
    class Parser {
        <<abstract>>
        +parse()
    }
    
    class PokerStarsParser {
        +parse()
    }
    
    %% Enums and constants
    class BettingStructure {
        <<enumeration>>
        FIXED_LIMIT
        POT_LIMIT
        NO_LIMIT
    }
    
    class Automation {
        <<enumeration>>
        ANTE_POSTING
        BET_COLLECTION
        BLIND_OR_STRADDLE_POSTING
        HOLE_CARDS_SHOWING_OR_MUCKING
        HAND_KILLING
        CHIPS_PUSHING
        CHIPS_PULLING
    }
    
    class Mode {
        <<enumeration>>
        TOURNAMENT
        CASH_GAME
    }
    
    class Label {
        <<enumeration>>
        HIGH_CARD
        ONE_PAIR
        TWO_PAIR
        THREE_OF_A_KIND
        STRAIGHT
        FLUSH
        FULL_HOUSE
        FOUR_OF_A_KIND
        STRAIGHT_FLUSH
    }
    
    %% Relationships
    Poker <|-- NoLimitTexasHoldem
    Poker <|-- FixedLimitTexasHoldem
    Poker <|-- PotLimitOmahaHoldem
    Poker <|-- FixedLimitBadugi
    
    Hand <|-- StandardHighHand
    Hand <|-- OmahaHoldemHand
    Hand <|-- BadugiHand
    Hand <|-- ShortDeckHoldemHand
    
    Lookup <|-- StandardLookup
    Lookup <|-- BadugiLookup
    Lookup <|-- ShortDeckHoldemLookup
    
    Parser <|-- PokerStarsParser
    
    Poker --> State : creates
    Poker --> Hand : uses
    Poker --> BettingStructure : has
    Poker --> Automation : configured with
    
    Hand --> Lookup : uses
    Hand --> Card : composed of
    
    State --> Card : manages
    State --> Mode : operates in
    
    Lookup --> Entry : returns
    Entry --> Label : has
    
    Deck --> Card : contains
    
    Statistics --> Hand : analyzes
    HandHistory --> State : creates
```

## Architecture Overview

PokerKit is a comprehensive Python poker library with a well-structured architecture. The key components include:

### Core Abstractions
- **Poker** - Base class for game variants (Texas Hold'em, Omaha, Badugi, etc.)
- **Hand** - Abstract hand evaluation with specific implementations
- **State** - Game state management with player actions
- **Lookup** - Hand strength evaluation algorithms

### Key Features
- Multiple poker variants with different betting structures
- Comprehensive hand evaluation system
- Game state automation capabilities
- Hand history parsing from major poker sites
- Statistical analysis tools for equity calculations

The library supports tournament and cash game modes, with extensive automation options for seamless game simulation.