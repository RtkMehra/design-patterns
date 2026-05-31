# State

## Analogy

A TCP connection goes through multiple states: `ESTABLISHED`, `LISTENING`, `CLOSED`. The same operation — say, `open()` — behaves differently depending on the current state. A naive implementation uses if/else or switch statements riddled with conditionals. The State pattern models each state as a separate class implementing a common interface. The `TCPConnection` delegates state-dependent behavior to its current state object, eliminating conditionals and making state transitions explicit.

## Intent

Lets an object alter its behavior when its internal state changes. It appears as if the object changed its class.

## Structure

- **Context**: Maintains a reference to a ConcreteState object that defines the current state. Delegates state-specific behavior to the state object.
- **State**: Declares the interface common to all concrete states.
- **ConcreteState**: Implements state-specific behavior. Each state defines its own response to the context's requests and may transition the context to a different state.

## C++

```cpp
#include <iostream>
#include <memory>
#include <string>

class MusicPlayer;

class State {
public:
    virtual ~State() = default;
    virtual void play(MusicPlayer* player) = 0;
    virtual void pause(MusicPlayer* player) = 0;
    virtual void stop(MusicPlayer* player) = 0;
    virtual std::string getName() const = 0;
};

class MusicPlayer {
public:
    void setState(std::shared_ptr<State> state) {
        state_ = std::move(state);
        std::cout << "State: " << state_->getName() << "\n";
    }

    void play() { state_->play(this); }
    void pause() { state_->pause(this); }
    void stop() { state_->stop(this); }

private:
    std::shared_ptr<State> state_;
    friend class PlayingState;
    friend class PausedState;
    friend class StoppedState;
};

class PlayingState : public State {
public:
    void play(MusicPlayer* player) override {
        std::cout << "Already playing.\n";
    }
    void pause(MusicPlayer* player) override {
        std::cout << "Pausing playback.\n";
        player->setState(std::make_shared<PausedState>());
    }
    void stop(MusicPlayer* player) override {
        std::cout << "Stopping playback.\n";
        player->setState(std::make_shared<StoppedState>());
    }
    std::string getName() const override { return "Playing"; }
};

class PausedState : public State {
public:
    void play(MusicPlayer* player) override {
        std::cout << "Resuming playback.\n";
        player->setState(std::make_shared<PlayingState>());
    }
    void pause(MusicPlayer* player) override {
        std::cout << "Already paused.\n";
    }
    void stop(MusicPlayer* player) override {
        std::cout << "Stopping from pause.\n";
        player->setState(std::make_shared<StoppedState>());
    }
    std::string getName() const override { return "Paused"; }
};

class StoppedState : public State {
public:
    void play(MusicPlayer* player) override {
        std::cout << "Starting playback.\n";
        player->setState(std::make_shared<PlayingState>());
    }
    void pause(MusicPlayer* player) override {
        std::cout << "Cannot pause — player is stopped.\n";
    }
    void stop(MusicPlayer* player) override {
        std::cout << "Already stopped.\n";
    }
    std::string getName() const override { return "Stopped"; }
};

int main() {
    MusicPlayer player;
    player.setState(std::make_shared<StoppedState>());

    player.play();
    player.pause();
    player.resume();
    player.stop();
    player.stop();
}
```

## JavaScript

```js
class MusicPlayer {
    constructor() {
        this.state = null;
        this.setState(new StoppedState());
    }

    setState(state) {
        this.state = state;
        console.log(`State: ${state.getName()}`);
    }

    play()  { this.state.play(this); }
    pause() { this.state.pause(this); }
    stop()  { this.state.stop(this); }
}

class PlayingState {
    getName() { return 'Playing'; }
    play(player) { console.log('Already playing.'); }
    pause(player) {
        console.log('Pausing playback.');
        player.setState(new PausedState());
    }
    stop(player) {
        console.log('Stopping playback.');
        player.setState(new StoppedState());
    }
}

class PausedState {
    getName() { return 'Paused'; }
    play(player) {
        console.log('Resuming playback.');
        player.setState(new PlayingState());
    }
    pause(player) { console.log('Already paused.'); }
    stop(player) {
        console.log('Stopping from pause.');
        player.setState(new StoppedState());
    }
}

class StoppedState {
    getName() { return 'Stopped'; }
    play(player) {
        console.log('Starting playback.');
        player.setState(new PlayingState());
    }
    pause(player) { console.log('Cannot pause — player is stopped.'); }
    stop(player) { console.log('Already stopped.'); }
}

const player = new MusicPlayer();
player.play();
player.pause();
player.play();
player.stop();
player.stop();
```

## TypeScript

```ts
interface State {
    play(player: MusicPlayer): void;
    pause(player: MusicPlayer): void;
    stop(player: MusicPlayer): void;
    getName(): string;
}

class MusicPlayer {
    private _state: State;

    constructor() {
        this._state = new StoppedState();
    }

    setState(state: State): void {
        this._state = state;
        console.log(`State: ${state.getName()}`);
    }

    play(): void  { this._state.play(this); }
    pause(): void { this._state.pause(this); }
    stop(): void  { this._state.stop(this); }
}

class PlayingState implements State {
    getName(): string { return 'Playing'; }
    play(player: MusicPlayer): void { console.log('Already playing.'); }
    pause(player: MusicPlayer): void {
        console.log('Pausing playback.');
        player.setState(new PausedState());
    }
    stop(player: MusicPlayer): void {
        console.log('Stopping playback.');
        player.setState(new StoppedState());
    }
}

class PausedState implements State {
    getName(): string { return 'Paused'; }
    play(player: MusicPlayer): void {
        console.log('Resuming playback.');
        player.setState(new PlayingState());
    }
    pause(player: MusicPlayer): void { console.log('Already paused.'); }
    stop(player: MusicPlayer): void {
        console.log('Stopping from pause.');
        player.setState(new StoppedState());
    }
}

class StoppedState implements State {
    getName(): string { return 'Stopped'; }
    play(player: MusicPlayer): void {
        console.log('Starting playback.');
        player.setState(new PlayingState());
    }
    pause(player: MusicPlayer): void {
        console.log('Cannot pause — player is stopped.');
    }
    stop(player: MusicPlayer): void { console.log('Already stopped.'); }
}

const player = new MusicPlayer();
player.play();
player.pause();
player.play();
player.stop();
player.stop();
```
