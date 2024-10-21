```plantuml
@startuml
class Game {
    - itsScore: int
    - itsBoard: QRect
    - itsPlayerZone: QRect
    + Game()
    + ~Game()
    + spawnCentipede(): void
    + moveBullet(): void
    + moveCentipede(): void
    + createMushrooms(): void
    + shoot(): void
    + isColliding(mushroom: Mushroom*, player: Player*): bool
    + isColliding(mushroom: Mushroom*, bullet: Bullet*): bool
    + isColliding(bullet: Bullet*, centipede: Centipede*): bool
    + isColliding(centipede: Centipede*, mushroom: Mushroom*): bool
    + isColliding(hitbox1: QRect, hitbox2:QRect): bool
    + checkCollisions(): void
    + centipedeMushroomCollision(* centipede Centipede):bool
    + centipedeBoardCollision(centipede * Centipede, board: Qrect): bool
    + sliceCentipede(): void
    + movePlayer(&direction : Direction): void
    + getItsCentipedes(): vector<Centipede*>*
    + getItsMushrooms(): vector<Mushroom*>*
    + getItsBullet(): Bullet*
    + getItsPlayer(): Player*
    + getItsScore(): int
    + getItsBoard(): int
    + setBoard(board: QRect): void
    + isGameWon(): bool
    + isGameLosed(): bool
}

class Centipede {
    - itsSpeed: int
    + Centipede(head: BodyPart* = nullptr)
    + ~Centipede()
    + moveForward(): void
    + getItsHead(): BodyPart*
}

class BodyPart {
    - itsHitBox: QRect
    - itsChild: BodyPart*
    - itsParent: BodyPart*
    - itsPosition: Position
    + BodyPart()
    + ~BodyPart()
    + getItsPosition(): Position
    + getItsChild(): BodyPart
    + getItsParent(): BodyPart
    + getItsHitBox(): QRect
    + setItsPosition(): void
    + setItsChild(): void
    + setItsParent(): void
    + setItsHitBox(): void
    + addChild(): void
}

class Mushroom {
    - itsHitBox: QRect
    - itsState: int
    - itsGridPosition: Position
    + Mushroom()
    + ~Mushroom()
    + damage(): void
    + getItsHitBox(): QRect
    + getItsState(): int
    + getItsGridPosition(): Position
    + setItsHitBox(hitBox: QRect): void
    + setItsGridPosition(position Position)
}

class Bullet {
    - itsHitBox: QRect
    - itsSpeed: int
    + Bullet()
    + ~Bullet()
    + updatePos(): void
    + getItsHitBox(): QRect
    + getItsPosition(): Position
}

class Player {
    - itsHP: int
    - itsHitBox: QRect
    - Position: itsPosition
    + Player(position: Position, size: int)
    + ~Player()
    + updatePos(direction: Direction): void
    + hit(): void
    + getItsHp(): void
    + getItsPosition(): Position
    + getItsHitBox(): QRect
    + setItsPosition(position Position): void
    + setItsHitBox(hitBox: QRect): void
}

class Widget {
    - itsDisplayTimer: QTimer *
    - itsCentipedeTimer: QTimer *
    - itsBulletTimer: QTimer *
    - itsPlayerTimer: QTimer *
    - itsCentiHead: QImage
    - itsCentiBody: QImage
    - itsAvatar: QImage
    - itsMushrooms: QImage
    - itsPlayerDirection: Direction
    - isGameStarted: bool
    + <<slot>> movePlayer(): void
    + <<slot>> moveCentipede(): void
    + <<slot>> moveBullet(): void
    + <<slot>> startGame(): void
    + <<slot>> backToMenu(): void
    # paintEvent(* event: QPaintEvent): void
    # override keyPressEvent(*event: QKeyEvent): void
    # override keyReleaseEvent(*event: QKeyEvent): void
    # override resizeEvent(*event: QResizeEvent): void
    # override keyPressEvent(* event: QKeyEvent): void
    # override keyReleaseEvent(* event: QKeyRe): void
    # drawCentipede(painter: Qpainter): void
    # drawPlayer(painter: Qpainter): void
    # drawBullet(painter: Qpainter): void
    # drawMushrooms(painter: Qpainter): void
    # drawHeadUpDisplay(painter: Qpainter): void
    #endGame(): void
}

struct Position {
    posX: int
    posY: int
}

struct Direction {
    dirX: int
    dirY: int
}

QWidget -|> Widget
Widget "1" -- "1" Game: - itsGame
Game "1" -- "1" Bullet: - itsBullet
Game "1" -- "1" Player: - itsPlayer
Game "1" -- "*" Mushroom: - itsMushrooms
Game "1" -- "*" Centipede: - itsCentipedes
Centipede "1" -- "1" BodyPart: - itsHead

Widget -> QKeyEvent: <<use>>
Widget -> QPainter: <<use>>
Widget -> Direction: <<use>>
BodyPart "1" -- "1" Position: - itsPosition
Mushroom "1" -- "1" Position: - itsPosition
Bullet "1" -- "1" Position: - itsPosition
Player "1" -- "1" Position: - itsPosition

Centipede "1" -- "1" Direction: - itsDirection


@enduml
```