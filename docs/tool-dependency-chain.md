# Tool dependency chain

This document records the direct dependency declarations found in `tools/*/tool.js`. An arrow means “the tool on the left declares a dependency on the tool on the right.” The loader requires dependencies to have been loaded and started first.

## High fan-in dependency hubs

These tools are the main shared hubs:

```text
EmitRedraw
├─ AdditionalGlyphs
├─ AnalysisContextActions
├─ BoardImage
├─ BetterBestArrow
├─ ChapterEditing
├─ ChapterNavigation
├─ ChapterPgnArea
├─ CommentStyling
├─ CommonTeams
├─ CustomEngineLevel
├─ EnhancedPgnImport
├─ ExplorerChessagine
├─ ExplorerEval
├─ ExplorerGambits
├─ ExplorerSettings
├─ ExplorerSnaps
├─ ExtendedInteractiveLesson
├─ ForkBehavior
├─ GameListOptions
├─ Highlight
├─ LinkToAnalysis
├─ MirrorBoard
├─ MobileExperience
├─ MoveAssistant
├─ MoveListOptions
├─ ObsIntegration
├─ OpeningExplorerUsers
├─ PieceValueCommand
├─ PlayerWarning
├─ PreviousStudyMenu
├─ ReadGameCommand
├─ ResizeExplorer
├─ ShapeRank
├─ ShowGameCount
├─ ShowKmaps
├─ ShowOpponentMoves
├─ ShowPawnStructure
├─ StickyAnalysis
├─ StudyLinks
├─ TranspositionArrows
├─ TrapValueCommand
└─ WikiFen

EmitChapterChange
├─ ChapterEditing
├─ ChapterNavigation
├─ ChapterInsert
├─ CommentStyling
├─ ExtendedInteractiveLesson
├─ ForkBehavior
├─ GamebookPlayClass
├─ MoveListOptions
├─ ObsIntegration
├─ QuickActions
├─ ResizeExplorer
├─ ShapeRank
├─ StickyPreview
├─ StudyLearnFromMistakes
└─ StudyLinks

DetectThirdParties
├─ AutoUnselectPiece
├─ AnalysisContextActions
├─ ChapterNameFromTags
├─ ChapterNavigation
├─ CustomChatButtons
├─ ExplorerSnaps
├─ ExtendedInteractiveLesson
├─ FriendsList
├─ Highlight
├─ MainPageElements
├─ MobileExperience
├─ Preferences
├─ PreviousStudyMenu
└─ Themes

CliCommands
├─ CopyPgnCommand
├─ HideBoardCommand
├─ PieceValueCommand
├─ ReadGameCommand
├─ ReadPositionCommand
├─ SearchMovesCommand
├─ SkipMoveCommand
└─ TrapValueCommand

ChessOps
├─ CalculationTrainer
├─ ChallengeOptions
├─ ChapterNameFromTags
├─ ExplorerChessagine
├─ ExplorerEval
├─ ExplorerGambits
├─ MainPageElements
├─ PgnEditor
├─ PuzzleDownload
├─ ShowOpponentMoves
└─ SkipMoveCommand
```

## Complete direct dependency list

| Tool | Direct dependencies |
|---|---|
| AddNotifications | `EmitRedraw`, `EmitContentLoaded` |
| AddToTeam | `AddNotifications` |
| AdditionalGlyphs | `EmitRedraw` |
| AnalysisContextActions | `EmitRedraw`, `CustomEngineLevel`, `ExportPGN`, `DetectThirdParties`, `Dialog` |
| AutoUnselectPiece | `DetectThirdParties` |
| BetterBestArrow | `EmitRedraw` |
| BlogHistory | `EmitRedraw`, `EmitContentLoaded` |
| BoardImage | `EmitRedraw` |
| CalculationTrainer | `Stockfish`, `ChessOps`, `Dialog` |
| CevalCache | `EmitCeval` |
| CevalDecimals | `EmitRedraw` |
| CevalLineOptions | `EmitRedraw`, `EmitCeval` |
| ChallengeOptions | `ChessOps` |
| ChapterClearArtifacts | `InterceptEventHandlers` |
| ChapterEditing | `EmitRedraw`, `EmitChapterChange`, `PgnEditor` |
| ChapterInsert | `EmitChapterChange` |
| ChapterNameFromTags | `DetectThirdParties`, `ChessOps`, `ExportPGN` |
| ChapterNavigation | `EmitRedraw`, `EmitChapterChange`, `DetectThirdParties` |
| ChapterPgnArea | `EmitRedraw`, `ExportPGN` |
| ChatForumBlogs | `Dialog`, `InterceptEventHandlers` |
| CommentEditing | `InterceptEventHandlers` |
| CommentStyling | `EmitRedraw`, `EmitChapterChange`, `EmitCommentChange` |
| CommonTeams | `EmitRedraw` |
| CopyPgnCommand | `ExportPGN`, `CliCommands` |
| CtrlArrowsRandomVariation | `RandomVariation` |
| CustomChatButtons | `DetectThirdParties`, `InterceptEventHandlers` |
| CustomEngineLevel | `EmitRedraw`, `EmitCeval` |
| DailyQuote | `Dialog` |
| EnhancedPgnImport | `EmitRedraw` |
| ExplorerChessagine | `EmitRedraw`, `ChessOps` |
| ExplorerEval | `EmitRedraw`, `ChessOps` |
| ExplorerGambits | `EmitRedraw`, `ChessOps` |
| ExplorerPractice | `EmitRedraw`, `DetectThirdParties`, `Stockfish`, `AdditionalGlyphs` |
| ExplorerSettings | `EmitRedraw` |
| ExplorerSnaps | `EmitRedraw`, `DetectThirdParties`, `InterceptEventHandlers` |
| ExtendedInteractiveLesson | `EmitRedraw`, `EmitChapterChange`, `RandomVariation`, `DetectThirdParties`, `InterceptEventHandlers` |
| ExtraChart | `EmitEsmLoaded`, `EmitChapterChange` |
| ExtraPieceSets | `D3` |
| ForkBehavior | `RandomVariation`, `EmitRedraw`, `EmitChapterChange`, `TranspositionBehavior`, `InterceptEventHandlers`, `Dialog` |
| FriendsList | `DetectThirdParties`, `InterceptEventHandlers`, `EmitContentLoaded`, `LobbyCrosstable` |
| FriendsPlaying | `FriendsList` |
| GameListOptions | `EmitRedraw`, `EmitContentLoaded` |
| GamebookPlayClass | `EmitChapterChange` |
| HideBoardCommand | `CliCommands` |
| Highlight | `EmitRedraw`, `DetectThirdParties`, `TranspositionBehavior` |
| KeyShortcuts | `EmitRedraw`, `ExplorerPractice`, `AdditionalGlyphs`, `SearchMovesCommand` |
| KeyboardHelp | `KeyShortcuts`, `AdditionalGlyphs`, `ExplorerPractice`, `SearchMovesCommand` |
| LichessLadders | `AddNotifications` |
| LinkToAnalysis | `EmitRedraw` |
| MainPageElements | `DetectThirdParties`, `ChessOps` |
| MchatOptions | `AddNotifications`, `EmitContentLoaded`, `InterceptEventHandlers` |
| MirrorBoard | `EmitRedraw` |
| MobileExperience | `EmitRedraw`, `EmitChapterChange`, `RandomVariation`, `DetectThirdParties`, `InterceptEventHandlers` |
| MoveAssistant | `EmitRedraw`, `Stockfish` |
| MoveListOptions | `EmitRedraw`, `EmitChapterChange`, `EmitCommentChange`, `DetectThirdParties`, `GamebookPlayClass`, `ExportPGN` |
| MovesFromTranspositions | `TranspositionBehavior` |
| ObsIntegration | `EmitChapterChange`, `EmitRedraw` |
| OneClickMove | `ExtendedInteractiveLesson`, `InterceptEventHandlers` |
| OpeningExplorerUsers | `EmitRedraw` |
| PgnEditor | `ChessOps`, `Stockfish`, `ExportPGN` |
| PieceValueCommand | `EmitRedraw`, `CliCommands`, `Stockfish` |
| PlayerExtraButtons | `EmitContentLoaded` |
| PlayerWarning | `EmitRedraw` |
| Preferences | `DetectThirdParties` |
| PreviousStudyMenu | `EmitRedraw`, `DetectThirdParties` |
| PuzzleDownload | `ChessOps`, `EmitRedraw`, `Dialog` |
| PuzzleHistory | `EmitPuzzleChange` |
| PuzzleIndex | `LocalDatabase`, `AddNotifications` |
| PuzzleOptions | `EmitPuzzleChange` |
| QuickActions | `EmitChapterChange` |
| RandomVariation | `TranspositionBehavior` |
| ReadGameCommand | `EmitRedraw`, `CliCommands` |
| ReadPositionCommand | `CliCommands` |
| RemoveChatLinkWarning | `InterceptEventHandlers` |
| ResizeExplorer | `EmitChapterChange`, `EmitRedraw` |
| SearchMovesCommand | `CliCommands`, `ExportPGN` |
| ShapeRank | `EmitRedraw`, `MobileExperience` |
| ShowDeviation | `EmitContentLoaded` |
| ShowFlags | `EmitPuzzleChange`, `EmitContentLoaded` |
| ShowGameCount | `EmitPuzzleChange`, `EmitContentLoaded` |
| ShowKmaps | `EmitRedraw`, `EmitContentLoaded` |
| ShowOpening | `EmitContentLoaded` |
| ShowOpponentMoves | `EmitRedraw`, `ChessOps` |
| ShowPawnStructure | `EmitRedraw`, `EmitContentLoaded` |
| SkipMoveCommand | `CliCommands`, `ChessOps` |
| StickyAnalysis | `EmitRedraw` |
| StickyPreview | `EmitChapterChange` |
| StudyFlairs | `EmitContentLoaded` |
| StudyLearnFromMistakes | `EmitRedraw`, `EmitChapterChange` |
| StudyLinks | `EmitChapterChange`, `EmitCommentChange`, `EmitRedraw`, `Dialog` |
| TeamStats | `AddNotifications` |
| Themes | `DetectThirdParties`, `InterceptEventHandlers` |
| TimelineNotify | `AddNotifications` |
| TranspositionArrows | `EmitRedraw`, `RandomVariation` |
| TrapValueCommand | `EmitRedraw`, `CliCommands` |
| TvOptions | `EmitContentLoaded` |
| WikiFen | `EmitRedraw` |

## Reading the graph

- Dependencies are direct declarations only; transitive chains must be followed recursively.
- The loader does not calculate this graph dynamically. It loads tools in the order listed in `scripts/lichessTools-init.js` and validates that dependencies already exist.
- Some declarations are “lifecycle/event” dependencies, not large libraries. For example, `EmitRedraw` provides a shared event, while `ChessOps`, `D3`, and `Stockfish` provide heavier optional capabilities.
- `FriendsList` explicitly documents its `LobbyCrosstable` dependency as a workaround, so not every edge represents a clean architectural ownership relationship.
