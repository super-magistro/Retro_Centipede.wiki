```mermaid
classDiagram
    class Game {
        - int itsScore
        - QRect itsBoard
        - QRect itsPlayerZone
        + Game()
        + ~Game()
        + spawnCentipede(): void
        + moveBullet(): void
        + moveCentipede(): void
        + createMushrooms(): void
        + shoot(): void
        + isColliding(Mushroom*, Player*): bool
        + isColliding(Mushroom*, Bullet*): bool
        + isColliding(Bullet*, Centipede*): bool
        + isColliding(Centipede*, Mushroom*): bool
        + isColliding(QRect, QRect): bool
        + checkCollisions(): void
        + centipedeMushroomCollision(Centipede*): bool
        + centipedeBoardCollision(Centipede*, QRect): bool
        + sliceCentipede(): void
        + movePlayer(Direction &): void
        + getItsCentipedes(): vector<Centipede*>*
        + getItsMushrooms(): vector<Mushroom*>*
        + getItsBullet(): Bullet*
        + getItsPlayer(): Player*
        + getItsScore(): int
        + getItsBoard(): QRect
        + setBoard(QRect): void
        + isGameWon(): bool
        + isGameLosed(): bool
    }

    class Centipede {
        - int itsSpeed
        + Centipede(BodyPart* head=nullptr)
        + ~Centipede()
        + moveForward(): void
        + getItsHead(): BodyPart*
    }

    class BodyPart {
        - QRect itsHitBox
        - BodyPart* itsChild
        - BodyPart* itsParent
        - Position itsPosition
        + BodyPart()
        + ~BodyPart()
        + getItsPosition(): Position
        + getItsChild(): BodyPart
        + getItsParent(): BodyPart
        + getItsHitBox(): QRect
        + setItsPosition(Position): void
        + setItsChild(BodyPart*): void
        + setItsParent(BodyPart*): void
        + setItsHitBox(QRect): void
        + addChild(BodyPart*): void
    }

    class Mushroom {
        - QRect itsHitBox
        - int itsState
        - Position itsGridPosition
        + Mushroom()
        + ~Mushroom()
        + damage(): void
        + getItsHitBox(): QRect
        + getItsState(): int
        + getItsGridPosition(): Position
        + setItsHitBox(QRect): void
        + setItsGridPosition(Position): void
    }

    class Bullet {
        - QRect itsHitBox
        - int itsSpeed
        + Bullet()
        + ~Bullet()
        + updatePos(): void
        + getItsHitBox(): QRect
        + getItsPosition(): Position
    }

    class Player {
        - int itsHP
        - QRect itsHitBox
        - Position itsPosition
        + Player(Position, int size)
        + ~Player()
        + updatePos(Direction): void
        + hit(): void
        + getItsHp(): int
        + getItsPosition(): Position
        + getItsHitBox(): QRect
        + setItsPosition(Position): void
        + setItsHitBox(QRect): void
    }

    class Widget {
        - QTimer* itsDisplayTimer
        - QTimer* itsCentipedeTimer
        - QTimer* itsBulletTimer
        - QTimer* itsPlayerTimer
        - QImage itsCentiHead
        - QImage itsCentiBody
        - QImage itsAvatar
        - QImage itsMushrooms
        - Direction itsPlayerDirection
        - bool isGameStarted
        + movePlayer(): void
        + moveCentipede(): void
        + moveBullet(): void
        + startGame(): void
        + backToMenu(): void
        # paintEvent(QPaintEvent*): void
        # keyPressEvent(QKeyEvent*): void
        # keyReleaseEvent(QKeyEvent*): void
        # resizeEvent(QResizeEvent*): void
        # drawCentipede(QPainter*): void
        # drawPlayer(QPainter*): void
        # drawBullet(QPainter*): void
        # drawMushrooms(QPainter*): void
        # drawHeadUpDisplay(QPainter*): void
        # endGame(): void
    }

    class Position {
        int posX
        int posY
    }

    class Direction {
        int dirX
        int dirY
    }

    Widget --> Game : itsGame
    Game --> Bullet : itsBullet
    Game --> Player : itsPlayer
    Game --> Mushroom : itsMushrooms
    Game --> Centipede : itsCentipedes
    Centipede --> BodyPart : itsHead
    BodyPart --> Position : itsPosition
    Mushroom --> Position : itsPosition
    Bullet --> Position : itsPosition
    Player --> Position : itsPosition
    Centipede --> Direction : itsDirection

```