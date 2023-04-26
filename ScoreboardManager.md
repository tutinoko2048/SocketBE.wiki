# ScoreboardManager Class

## Methods
### resolveObjective()
`static resolveObjective(objective: string | ScoreboardObjective): string`  

### getObjectives()
`getObjectives(): Promise<ScoreboardObjective[]>`  

### getObjective()
`getObjective(objectiveId: string): Promise<ScoreboardObjective | undefined>`  

### addObjective()
`addObjective(objectiveId: string, displayName?: string): Promise<ScoreboardObjective | null>`  

### removeObjective()
`removeObjective(objectiveId: string | ScoreboardObjective): Promise<boolean>`  

### getScores()
`getScores(player: string): Promise<{ [objective: string]: number }>`  

### getScore()
`getScore(player: string, objectiveId: string | ScoreboardObjective): Promise<number | null>`  

### setScore()
`setScore(player: string, objectiveId: string | ScoreboardObjective, score: number): Promise<number | null>`  

### addScore()
`addScore(player: string, objectiveId: string | ScoreboardObjective, score: number): Promise<number | null>`  

### removeScore()
`removeScore(player: string, objectiveId: string | ScoreboardObjective, score: number): Promise<number | null>`  

### resetScore()
`resetScore(player: string, objectiveId?: string | ScoreboardObjective): Promise<boolean>`  

### setDisplay()
`setDisplay(displaySlotId: string, objectiveId: string | ScoreboardObjective | undefined, sortOrder: 'ascending' | 'descending' | undefined): Promise<boolean>`  
