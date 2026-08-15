# Preliminary tool-to-page map

This is a working map of where tools appear to be used. It is based on route checks, Lichess selectors, and the feature preference categories in each tool. It is not yet a runtime routing table: all tools are currently loaded for every matching Lichess page.

## Page groups

| Lichess page or surface | Tools with a strong code signal | Typical signals |
|---|---|---|
| Analysis board (`/analysis`, `/editor`, imported games) | `EmitCeval`, `EmitRedraw`, `EmitContentLoaded`, `CustomEngineLevel`, `EnhancedPgnImport`, `ExportPGN`, `AnalysisContextActions`, `AdditionalGlyphs`, `MoveListOptions`, `TranspositionArrows`, `ExplorerEval`, `ExplorerGambits`, `ExplorerSettings`, `ExplorerSnaps`, `ExplorerPractice`, `OpeningExplorerUsers`, `ShowOpening`, `ShowPawnStructure`, `BoardImage`, `MirrorBoard`, `BoardStyle`, `FixCoords`, `ResizeExplorer`, `StickyAnalysis`, `StickyPreview`, `QuickActions`, `LinkToAnalysis`, `CevalCache`, `CevalDecimals`, `CevalLineOptions`, `SearchMovesCommand`, `ReadGameCommand`, `ReadPositionCommand`, `CopyPgnCommand`, `SkipMoveCommand`, `TrapValueCommand`, `PieceValueCommand`, `HideBoardCommand`, `KeyboardHelp`, `KeyShortcuts` | `lichess.analysis`, `main.analyse`, explorer selectors, or analysis preferences |
| Study analysis and study chapters | `TranspositionBehavior`, `RandomVariation`, `GamebookPlayClass`, `EmitChapterChange`, `EmitCommentChange`, `ChapterNavigation`, `ChapterEditing`, `ChapterInsert`, `ChapterPgnArea`, `ChapterNameFromTags`, `CommentEditing`, `CommentStyling`, `StudyLinks`, `StudyTopics`, `StudyLearnFromMistakes`, `WikiFen`, `ExtendedInteractiveLesson`, `ForkBehavior`, `OneClickMove`, `VoiceInput`, `PreviousStudyMenu`, `StudyFlairs`, `ExtraChart`, `PgnEditor` | `lichess.analysis.study`, `/study/`, study comments, chapters, or study-specific controls |
| Puzzle play and puzzle dashboard | `EmitPuzzleChange`, `PuzzleOptions`, `PuzzleHistory`, `ShowFlags`, `ShowGameCount`, `PuzzleDownload`, `PuzzleIndex`, `ProfilePuzzleTab`, `PuzzleOptions`, `MoveAssistant`, `PlayerWarning`, `VoiceInput` | `lichess.analysis.puzzle`, `/training`, puzzle events, or puzzle preferences |
| Game and round pages | `SoundOptions`, `MobileExperience`, `MoveAssistant`, `BoardImage`, `MirrorBoard`, `BoardStyle`, `FixCoords`, `ShowOpponentMoves`, `PlayerWarning`, `ActiveIcon`, `AutoUnselectPiece`, `OneClickMove`, `CustomEngineLevel`, `QuietModeAllTabs`, `ShapeRank`, `CevalDecimals` | Board selectors, round data, game controls, or play preferences |
| TV and tournament pages | `TvOptions`, `TournamentTopBoard`, `MainPageElements`, `ShowGameCount`, `SoundOptions`, `ActiveIcon`, `QuietModeAllTabs` | TV selectors, tournament IDs, or `category: 'TV'` preferences |
| Lichess home/lobby | `MainPageElements`, `FriendsList`, `FriendsPlaying`, `CommonTeams`, `LobbyCrosstable`, `LobbyRatingDiff`, `TeamStats`, `DailyQuote`, `ShowKmaps`, `QuietModeAllTabs` | lobby selectors, team/friend widgets, or main-page preferences |
| Forums, inbox, blogs, and profile pages | `ChatForumBlogs`, `MchatOptions`, `BlogAutosave`, `BlogHistory`, `BlogTableOfContents`, `ProfileTimeline`, `ProfileSlider`, `PlayerExtraButtons`, `RemoveChatLinkWarning`, `VoiceInput`, `FriendsList` | `/inbox`, `/forum`, `/profile`, `/@/.../blog`, or communication selectors |
| Teams and team pages | `CommonTeams`, `AddToTeam`, `TeamStats`, `FriendsList`, `ChatForumBlogs`, `MchatOptions`, `LichessLadders` | `/team`, team selectors, team preferences, or external Lichess Ladders integration |
| Commands and cross-page utilities | `CliCommands`, `SearchMovesCommand`, `CopyPgnCommand`, `ReadGameCommand`, `ReadPositionCommand`, `SkipMoveCommand`, `HideBoardCommand`, `TrapValueCommand`, `PieceValueCommand`, `Preferences`, `Themes`, `DetectThirdParties`, `InterceptEventHandlers`, `FixAbortController`, `FixSnabdom`, `FixChessgroundResize`, `FixWakeLock`, `EmitEsmLoaded`, `PageInitData`, `Crowdin`, `Dialog`, `Feedback`, `AddNotifications` | No single page, global extension behavior, or infrastructure role |

## Important caveats

- A tool can belong to more than one group. For example, `ShowOpening` supports analysis boards, mini-games, and some game surfaces.
- Some tools use Lichess events and selectors instead of explicit pathname checks. Those assignments are inferred from the code.
- A preference category such as `analysis`, `study`, or `puzzles` is a useful hint, not proof that the tool only runs on that route.
- `start()` methods often perform their own page checks. This is the next source of truth to extract if this map becomes a routing system.
- Global tools and event emitters should remain available before page-specific tools are started.

## Suggested next refinement

Add explicit metadata to each tool, such as `pages = ['analysis', 'study']`, only after validating its current `start()` page checks. That would make this document executable rather than maintaining a second, potentially stale classification by hand.
