```mermaid
classDiagram
    class Game {
        -itsScore: int
        -itsBoard: QRect
        -itsPlayerZone: QRect
        -itsCentipedeZone: QRect
        -treatedCentipedes: vector~Centipede*~
        -itsCurrentLevel: int
        -isRafaleActive: bool
        -isPiercingActive: bool
        -itsMarkedMushroom: vector~Mushroom*~
        +Game()
        +~Game()
        +spawnCentipede(): void
        +createMushrooms(): void
        +shoot(): void
        +moveBullet(): void
        +moveCentipede(): void
        +isColliding(mushroom: Mushroom, player: Player): bool
        +isColliding(mushroom: Mushroom, bullet: Bullet): bool
        +isColliding(bullet: Bullet, centipede: Centipede): bool
        +isColliding(centipede: Centipede, mushroom: Mushroom): bool
        +isColliding(hitbox1: QRect, hitbox2: QRect): bool
        +checkCollisions(): void
        +sliceCentipede(): void
        +movePlayer(direction: Direction): void
        +movePowerUps(): void
        +centipedeMushroomCollision(centipede: Centipede): bool
        +centipedeBoardCollision(centipede: Centipede, board: QRect): bool
        +centipedeToCentipedeCollision(centipede: Centipede): bool
    }

    class Leaderboard {
        -itsFileName: string
        -itsBestScores: map~string, int~
        +Leaderboard(filename: string)
        +addScore(newScore: int, username: string): void
        +extract(): void
        +save(): void
    }

    class Centipede {
        -itsHead: BodyPart*
        -itsTail: BodyPart*
        -itsDirection: Direction
        -isGoingDown: bool
        -reachedBottom: bool
        -wasMovingRight: bool
        -wasMovingLeft: bool
        +Centipede(head: BodyPart* = nullptr)
        +~Centipede()
        +moveForward(): void
        +getItsHead(): BodyPart*
        +getItsTail(): BodyPart*
        +setItsTail(tail: BodyPart*): BodyPart*
        +setItsDirection(dir: Direction): BodyPart*
        +getNextPosition(distance: int): Position
        +getItsDirection(): Direction
        +hasReachedBottom(): bool
        +isVerticalDirection(): bool
        +setVerticalDirection(isCentipedeGoingDown: bool): void
        +setHasReachedBottom(hasReachedBottom: bool): void
        +setWasMovingRight(value: bool): void
        +setWasMovingLeft(value: bool): void
        +getWasMovingRight(): bool
        +getWasMovingLeft(): bool
    }

    class BodyPart {
        -itsHitBox: QRect
        -itsChild: BodyPart*
        -itsParent: BodyPart*
        -itsPosition: Position
        -itsTargetPos: Position
        -itsPreviousPosition: Position
        +BodyPart()
        +~BodyPart()
        +getItsPosition(): Position
        +getItsPreviousPosition(): Position
        +getItsChild(): BodyPart*
        +getItsParent(): BodyPart*
        +getItsHitBox(): QRect
        +setItsPosition(position: Position): void
        +setItsChild(child: BodyPart*): void
        +setItsParent(parent: BodyPart*): void
        +setItsHitBox(hitbox: QRect): void
        +addChild(child: BodyPart*): void
        +setItsTargetPos(targetPos: Position): void
        +updatePos(): void
        +getNextTarget(centipedeDir: Direction, caseLength: int)
    }

    class Mushroom {
        -itsHitBox: QRect
        -itsState: int
        -itsGridPosition: Position
        +Mushroom(x: int, y: int, size: int, gridPosition: Position)
        +~Mushroom()
        +damage(): void
        +getItsHitBox(): QRect
        +getItsState(): int
        +getItsGridPosition(): Position
        +setItsHitBox(hitBox: QRect): void
        +setItsGridPosition(position: Position): void
    }

    class Bullet {
        -itsHitBox: QRect
        -itsPosition: Position
        +Bullet(x: int, y: int, size: int)
        +~Bullet()
        +updatePos(): void
        +getItsHitBox(): QRect
        +getItsPosition(): Position
        +setItsPosition(position: Position): void
    }

    class Player {
        -itsHP: int
        -itsHitBox: QRect
        -itsPosition: Position
        +Player(position: Position, size: int)
        +~Player()
        +updatePos(direction: Direction): void
        +hit(): void
        +getItsPosition(): Position
        +getItsHp(): int
        +getItsHitBox(): QRect
        +setItsPosition(position: Position): void
        +setItsHitBox(hitBox: QRect): void
    }

    class PowerUp {
        -itsType: powerupType
        -itsHitBox: QRect
        -itsPos: Position
        +PowerUp(type: powerupType)
        +getItsPosition(): Position
        +getItsHitbox(): QRect
        +getItsType(): powerupType
        +setItsPosition(newPos: Position): void
        +setItsHitbox(newHitbox: QRect): void
    }

    class Spider {
        -itsHitBox: QRect
        -itsDirection: Direction
        -itsHorizontaleDirection: int
        +Spider(x: int, y: int, size: int)
        +getItsHitBox(): QRect
        +setItsHitBox(hitbox: QRect): void
        +getItsDirection(): Direction
        +setItsDirection(direction: Direction)
        +getItsHorizontaleDirection(): int
        +setItsHorizontaleDirection(horizontalDirection: int): void
        +move(): void
    }

    class Widget {
        -itsDisplayTimer: QTimer*
        -itsCentipedeTimer: QTimer*
        -itsBulletTimer: QTimer*
        -itsPlayerTimer: QTimer*
        -itsPowerUpMovementTimer: QTimer*
        -itsRafaleTimer: QTimer*
        -itsPiercingTimer: QTimer*
        -itsSpiderAppearTimer: QTimer*
        -itsSpiderTimer: QTimer*
        -itsCentiHeadImg: QImage
        -itsCentiBodyImg: QImage
        -itsCentiTailImg: QImage
        -itsPlayerImg: QImage
        -itsMushState1Img: QImage
        -itsMushState2Img: QImage
        -itsMushState3Img: QImage
        -itsMushState4Img: QImage
        -itsSpiderImg: QImage
        -itsBulletImg: QImage
        -itsRafalePuImg: QImage
        -itsTranspercantPuImg: QImage
        -itsHerbicidePuImg: QImage
        -itsGrassTexture: QImage
        -itsDarkGrassTexture: QImage
        -itsPlayerDirection: Direction
        -isGameStarted: bool
        -isGamePaused: bool
        -remainingRafaleShots: int
        -itsElapsedTime: int
        -itsSpiderAppearProbability: int
        +Widget(parent: QWidget)
        +~Widget()
        +movePlayer(): void
        +moveCentipede(): void
        +moveBullet(): void
        +movePowerUps(): void
        +moveSpider(): void
        +startGame(): void
        +resumeGame(): void
        +endGame(): void
        +backToMenu(): void
        +displayLeaderboard(): void
        +processNewScore(): void
        +goToHowToPlay(): void
        +rafaleShot(): void
        +piercingEnd(): void
        +spiderAppear(): void
    }

    class Position {
        posX: int
        posY: int
    }

    class Direction {
        dirX: int
        dirY: int
    }

    class powerupType {
        rafale
        transpercant
        herbicide
    }

    Widget --|> Game : "1"
    Widget --|> Leaderboard : "1"
    Game --> Bullet : "1"
    Game --> Player : "1"
    Game --> Mushroom : "1..*"
    Game --> Centipede : "1..*"
    Game --> PowerUp : "1..*"
    Game --> Spider : "0..1"
    Centipede --> BodyPart : "1..*"
    BodyPart --> QRect : "1"
    Bullet --> QRect : "1"
    Bullet --> Position : "1"
    Mushroom --> QRect : "1"
    Mushroom --> Position : "1"
    Player --> QRect : "1"
    Player --> Position : "1"
    PowerUp --> QRect : "1"
    PowerUp --> Position : "1"
    Spider --> QRect : "1"
    Spider --> Direction : "1"
    Spider --> Position : "1"
    Direction --> Position : "1"

```