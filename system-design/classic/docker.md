# Docker / Container Runtime

## Problem Statement

Containerization democratized software deployment by packaging applications with their dependencies into lightweight, isolated environments. A container engine must orchestrate image construction from Dockerfiles (each instruction producing a read-only layer), manage the full container lifecycle (create, start, stop, exec, rm), enforce resource limits through cgroups, provide network isolation across multiple modes (bridge, host, overlay), support persistent storage via volume mounting, and interact with remote registries for image distribution. The core challenge is composing a layered filesystem model, a robust state machine for container lifecycle, and pluggable storage/networking backends — all while maintaining the "build once, run anywhere" guarantee.

## Requirements

### Functional
- Dockerfile build processing: FROM → RUN → COPY → ADD → CMD → ENTRYPOINT → ENV → EXPOSE with layer caching
- Image layering via UnionFS: stacked read-only layers with a thin writable container layer
- Container lifecycle: create, start, stop, pause, unpause, exec, rm — each with proper state transitions
- Namespace isolation: PID, network, mount, user, UTS namespaces
- Cgroup resource limits: CPU shares, memory limits, block I/O
- Image registry: push, pull with layer deduplication and caching proxy
- Volume management: bind mounts, named volumes, tmpfs mounts
- Networking: bridge (default NAT), host (shared namespace), overlay (multi-host)

### Non-functional
- **Performance:** Container startup < 100ms; image pull with layer parallelism
- **Isolation:** Strong process isolation via kernel namespaces; root-in-container ≠ root-on-host
- **Portability:** OCI-compliant images run on any container runtime
- **Scalability:** Hundreds of containers per host; thousands with orchestration
- **Security:** Seccomp, AppArmor/SELinux profiles, read-only rootfs, user namespace remapping

## Core Entities / Domain Model

| Entity | Description |
|---|---|
| `ImageLayer` | Immutable read-only filesystem diff; identified by content hash; points to parent |
| `DockerImage` | Ordered stack of `ImageLayer`s with metadata (config, entrypoint, env) |
| `Container` | Running instance: writable layer + image + namespace config + cgroup config + state |
| `ContainerState` | Enum: CREATED, RUNNING, PAUSED, STOPPED, REMOVED |
| `Dockerfile` | Parsed sequence of build instructions |
| `BuildInstruction` | Single Dockerfile step (FROM, RUN, COPY, CMD, etc.) |
| `BuildContext` | Files sent to build daemon; directory tree for COPY/ADD |
| `DockerDaemon` | Singleton orchestrator — manages images, containers, builds, volumes |
| `ContainerRuntime` | Low-level runtime (runC) — creates namespaces, cgroups, mounts |
| `Network` | Abstract network interface; implementations for bridge/host/overlay |
| `Volume` | Persistent storage outside container layer; bind or named |
| `Registry` | Remote image repository; push/pull with layer caching |
| `NamespaceConfig` | Bitmask of kernel namespaces to isolate |

## Class Diagram

```mermaid
classDiagram
    class ImageLayer {
        +string layerId
        +string contentHash
        +long sizeBytes
        +string parentId
        +string diffPath
        +getParent() ImageLayer
        +getContents() List~string~
    }

    class DockerImage {
        +string imageId
        +string repository
        +string tag
        +ImageLayer topLayer
        +Map~string, string~ config
        +List~string~ entrypoint
        +List~string~ cmd
        +Map~string, string~ env
        +List~int~ exposedPorts
        +addLayer(ImageLayer) void
        +getLayers() List~ImageLayer~
        +getLayerCount() int
    }

    class Container {
        +string containerId
        +DockerImage image
        +ImageLayer writableLayer
        +ContainerState state
        +NamespaceConfig nsConfig
        +CgroupConfig cgroupConfig
        +NetworkConfig netConfig
        +List~Volume~ volumes
        +int pid
        +create() void
        +start() void
        +stop() void
        +pause() void
        +unpause() void
        +exec(String[] cmd) int
        +remove() void
        +getState() ContainerState
    }

    class ContainerState {
        <<enumeration>>
        CREATED
        RUNNING
        PAUSED
        STOPPED
        REMOVED
    }

    class Dockerfile {
        +List~BuildInstruction~ instructions
        +addInstruction(BuildInstruction) void
        +parse(String content) Dockerfile
    }

    class BuildInstruction {
        <<abstract>>
        +string instructionType
        +bool cacheable
        +execute(BuildContext) ImageLayer
    }

    class FromInstruction {
        +string baseImage
        +string tag
        +execute(BuildContext) ImageLayer
    }

    class RunInstruction {
        +string command
        +string shell
        +execute(BuildContext) ImageLayer
    }

    class CopyInstruction {
        +string source
        +string destination
        +execute(BuildContext) ImageLayer
    }

    class CmdInstruction {
        +List~string~ command
        +execute(BuildContext) ImageLayer
    }

    class BuildContext {
        +string buildPath
        +Map~string, string~ files
        +Map~string, string~ buildArgs
        +readFile(string path) string
    }

    class DockerDaemon {
        <<singleton>>
        -Map~string, DockerImage~ images
        -Map~string, Container~ containers
        -ContainerRuntime runtime
        -RegistryProxy registry
        +build(Dockerfile, BuildContext) DockerImage
        +createContainer(DockerImage, Config) Container
        +pullImage(string repo, string tag) DockerImage
        +pushImage(string repo, DockerImage) void
        +listContainers() List~Container~
        +removeImage(string imageId) void
    }

    class ContainerRuntime {
        <<singleton>>
        +createNamespaces(NamespaceConfig) void
        +applyCgroups(CgroupConfig) void
        +mountRootfs(ImageLayer, ImageLayer) void
        +execInContainer(int pid, string[] cmd) int
    }

    class NamespaceConfig {
        +bool pid
        +bool network
        +bool mount
        +bool user
        +bool uts
        +bool ipc
    }

    class CgroupConfig {
        +long cpuShares
        +long memoryLimitBytes
        +long memorySwapBytes
        +long blockIoWeight
        +int pidsLimit
    }

    class Network {
        <<interface>>
        +getName() string
        +connect(Container) void
        +disconnect(Container) void
        +getGateway() string
        +getSubnet() string
    }

    class BridgeNetwork {
        +string gateway
        +string subnet
        +string bridgeName
        +connect(Container) void
        +disconnect(Container) void
    }

    class HostNetwork {
        +connect(Container) void
        +disconnect(Container) void
    }

    class OverlayNetwork {
        +string vxlanId
        +string subnet
        +connect(Container) void
        +disconnect(Container) void
    }

    class Volume {
        +string volumeId
        +string mountPoint
        +string driver
        +Map~string, string~ opts
        +mount(string containerPath) void
        +unmount() void
    }

    class RegistryProxy {
        -string registryUrl
        -Map~string, ImageLayer~ layerCache
        +pullLayer(string layerHash) ImageLayer
        +pushLayer(ImageLayer) void
        +getManifest(string repo, string tag) DockerImage
        +listTags(string repo) List~string~
    }

    class NetworkConfig {
        +string networkMode
        +List~string~ portMappings
        +List~string~ dnsServers
    }

    DockerDaemon --> ContainerRuntime : manages
    DockerDaemon --> "many" DockerImage : owns
    DockerDaemon --> "many" Container : manages
    DockerDaemon --> RegistryProxy : delegates registry ops

    DockerImage --> ImageLayer : composed of
    ImageLayer --> ImageLayer : parent

    Container --> DockerImage : created from
    Container --> ImageLayer : writableLayer
    Container --> ContainerState : has
    Container --> NamespaceConfig : configured with
    Container --> CgroupConfig : limited by
    Container --> Network : connected to
    Container --> "many" Volume : mounts

    BuildInstruction <|.. FromInstruction
    BuildInstruction <|.. RunInstruction
    BuildInstruction <|.. CopyInstruction
    BuildInstruction <|.. CmdInstruction
    Dockerfile --> "many" BuildInstruction : contains
    BuildInstruction --> BuildContext : executes against

    Network <|.. BridgeNetwork
    Network <|.. HostNetwork
    Network <|.. OverlayNetwork

    ContainerRuntime --> NamespaceConfig : creates
    ContainerRuntime --> CgroupConfig : applies
```

## Design Patterns Used

| Pattern | Application |
|---|---|
| **Builder** | `Dockerfile` parsing uses step-by-step construction; `DockerImage` built by stacking layers |
| **Composite** | `ImageLayer` tree — layers stacked on parent; `DockerImage` composed of layer chain |
| **Prototype** | `Container` created from `DockerImage` — clone image + add writable layer + new namespaces |
| **Strategy** | Networking — `BridgeNetwork`, `HostNetwork`, `OverlayNetwork` interchangeable |
| **Strategy** | Storage driver (conceptual) — AUFS, Overlay2, DeviceMapper |
| **Command** | Container lifecycle commands — `CreateCommand`, `StartCommand`, `StopCommand`, `ExecCommand` |
| **Proxy** | `RegistryProxy` caches layers; transparent pull-through for image registry |
| **Singleton** | `DockerDaemon`, `ContainerRuntime` — single entry points per host |
| **Factory Method** | `NetworkFactory` creates correct network type from config string |

## Implementation

### C++17

```cpp
#include <algorithm>
#include <chrono>
#include <functional>
#include <iostream>
#include <map>
#include <memory>
#include <mutex>
#include <optional>
#include <set>
#include <sstream>
#include <stdexcept>
#include <string>
#include <unordered_map>
#include <unordered_set>
#include <vector>

// ============================================================
// Enums and Domain Types
// ============================================================

enum class ContainerState { CREATED, RUNNING, PAUSED, STOPPED, REMOVED };

std::string stateToString(ContainerState s) {
    switch (s) {
        case ContainerState::CREATED: return "created";
        case ContainerState::RUNNING: return "running";
        case ContainerState::PAUSED:  return "paused";
        case ContainerState::STOPPED: return "stopped";
        case ContainerState::REMOVED: return "removed";
    }
    return "unknown";
}

struct NamespaceConfig {
    bool pid{true};
    bool network{true};
    bool mount{true};
    bool user{false};
    bool uts{true};
    bool ipc{false};
};

struct CgroupConfig {
    long cpuShares{1024};
    long memoryLimitBytes{0};        // 0 = unlimited
    long memorySwapBytes{0};
    long blockIoWeight{500};
    int pidsLimit{0};                // 0 = unlimited
};

struct NetworkConfig {
    std::string networkMode{"bridge"};
    std::vector<std::string> portMappings;
    std::vector<std::string> dnsServers;
};

// ============================================================
// Image Layer (Composite)
// ============================================================

class ImageLayer {
    std::string layerId_;
    std::string contentHash_;
    size_t sizeBytes_;
    std::string diffPath_;
    std::shared_ptr<ImageLayer> parent_;
public:
    ImageLayer(std::string layerId, std::string contentHash, size_t sizeBytes,
               std::string diffPath, std::shared_ptr<ImageLayer> parent = nullptr)
        : layerId_(std::move(layerId)), contentHash_(std::move(contentHash))
        , sizeBytes_(sizeBytes), diffPath_(std::move(diffPath))
        , parent_(std::move(parent)) {}

    const std::string& getLayerId() const { return layerId_; }
    const std::string& getContentHash() const { return contentHash_; }
    size_t getSizeBytes() const { return sizeBytes_; }
    std::shared_ptr<ImageLayer> getParent() const { return parent_; }

    std::vector<std::shared_ptr<ImageLayer>> getAncestry() const {
        std::vector<std::shared_ptr<ImageLayer>> layers;
        auto current = parent_;
        while (current) {
            layers.push_back(current);
            current = current->getParent();
        }
        return layers;
    }

    size_t getTotalSize() const {
        size_t total = sizeBytes_;
        if (parent_) total += parent_->getTotalSize();
        return total;
    }
};

// ============================================================
// Docker Image (built by Builder)
// ============================================================

class DockerImage {
    std::string imageId_;
    std::string repository_;
    std::string tag_;
    std::shared_ptr<ImageLayer> topLayer_;
    std::map<std::string, std::string> config_;
    std::vector<std::string> entrypoint_;
    std::vector<std::string> cmd_;
    std::map<std::string, std::string> env_;
    std::vector<int> exposedPorts_;
public:
    DockerImage(std::string imageId, std::string repository = "", std::string tag = "latest")
        : imageId_(std::move(imageId)), repository_(std::move(repository))
        , tag_(std::move(tag)) {}

    void setTopLayer(std::shared_ptr<ImageLayer> layer) { topLayer_ = std::move(layer); }
    void addConfig(const std::string& key, const std::string& value) { config_[key] = value; }
    void setEntrypoint(const std::vector<std::string>& ep) { entrypoint_ = ep; }
    void setCmd(const std::vector<std::string>& c) { cmd_ = c; }
    void setEnv(const std::map<std::string, std::string>& e) { env_ = e; }
    void addExposedPort(int port) { exposedPorts_.push_back(port); }

    const std::string& getImageId() const { return imageId_; }
    std::shared_ptr<ImageLayer> getTopLayer() const { return topLayer_; }

    std::vector<std::shared_ptr<ImageLayer>> getLayers() const {
        std::vector<std::shared_ptr<ImageLayer>> layers;
        if (!topLayer_) return layers;
        std::shared_ptr<ImageLayer> current = topLayer_;
        while (current) {
            layers.push_back(current);
            current = current->getParent();
        }
        std::reverse(layers.begin(), layers.end());
        return layers;
    }

    int getLayerCount() const {
        int count = 0;
        auto current = topLayer_;
        while (current) { ++count; current = current->getParent(); }
        return count;
    }
};

// ============================================================
// Volume
// ============================================================

class Volume {
    std::string volumeId_;
    std::string mountPoint_;
    std::string driver_;
    std::map<std::string, std::string> opts_;
public:
    Volume(std::string volumeId, std::string mountPoint, std::string driver = "local")
        : volumeId_(std::move(volumeId)), mountPoint_(std::move(mountPoint))
        , driver_(std::move(driver)) {}

    void mount(const std::string& containerPath) {
        std::cout << "[Volume] Mount " << volumeId_ << " at "
                  << containerPath << " (driver: " << driver_ << ")\n";
    }

    void unmount() {
        std::cout << "[Volume] Unmount " << volumeId_ << "\n";
    }
};

// ============================================================
// Network (Strategy)
// ============================================================

class Network {
public:
    virtual ~Network() = default;
    virtual std::string getName() const = 0;
    virtual void connect(const std::string& containerId) = 0;
    virtual void disconnect(const std::string& containerId) = 0;
    virtual std::string getGateway() const = 0;
};

class BridgeNetwork : public Network {
    std::string gateway_{"172.17.0.1"};
    std::string subnet_{"172.17.0.0/16"};
    std::string bridgeName_{"docker0"};
public:
    std::string getName() const override { return "bridge"; }
    void connect(const std::string& containerId) override {
        std::cout << "[Bridge] Attach " << containerId << " to "
                  << bridgeName_ << " (" << subnet_ << ")\n";
    }
    void disconnect(const std::string& containerId) override {
        std::cout << "[Bridge] Detach " << containerId << " from " << bridgeName_ << "\n";
    }
    std::string getGateway() const override { return gateway_; }
};

class HostNetwork : public Network {
public:
    std::string getName() const override { return "host"; }
    void connect(const std::string& containerId) override {
        std::cout << "[Host] Share host network stack with " << containerId << "\n";
    }
    void disconnect(const std::string& containerId) override {
        std::cout << "[Host] Detach " << containerId << " from host network\n";
    }
    std::string getGateway() const override { return "host"; }
};

class OverlayNetwork : public Network {
    std::string vxlanId_{"1"};
    std::string subnet_{"10.0.0.0/24"};
public:
    std::string getName() const override { return "overlay"; }
    void connect(const std::string& containerId) override {
        std::cout << "[Overlay] Attach " << containerId << " to VXLAN "
                  << vxlanId_ << " (" << subnet_ << ")\n";
    }
    void disconnect(const std::string& containerId) override {
        std::cout << "[Overlay] Detach " << containerId << " from VXLAN " << vxlanId_ << "\n";
    }
    std::string getGateway() const override { return "10.0.0.1"; }
};

// ============================================================
// Container Runtime (low-level operations)
// ============================================================

class ContainerRuntime {
    ContainerRuntime() = default;
public:
    static ContainerRuntime& getInstance() {
        static ContainerRuntime instance;
        return instance;
    }

    void createNamespaces(const NamespaceConfig& cfg) {
        std::cout << "[Runtime] Creating namespaces:";
        if (cfg.pid)     std::cout << " PID";
        if (cfg.network) std::cout << " NET";
        if (cfg.mount)   std::cout << " MNT";
        if (cfg.user)    std::cout << " USER";
        if (cfg.uts)     std::cout << " UTS";
        if (cfg.ipc)     std::cout << " IPC";
        std::cout << "\n";
    }

    void applyCgroups(const CgroupConfig& cfg) {
        std::cout << "[Runtime] Cgroups: cpu=" << cfg.cpuShares
                  << " mem=" << (cfg.memoryLimitBytes ? std::to_string(cfg.memoryLimitBytes) : "unlimited")
                  << " blkio=" << cfg.blockIoWeight << "\n";
    }

    void mountRootfs(const std::shared_ptr<ImageLayer>& topLayer,
                     const std::shared_ptr<ImageLayer>& writableLayer) {
        std::cout << "[Runtime] Mount UnionFS: " << writableLayer->getLayerId()
                  << " (rw) on top of " << topLayer->getLayerId() << " (ro)\n";
    }

    int execInContainer(int pid, const std::vector<std::string>& cmd) {
        std::cout << "[Runtime] exec in PID " << pid << ":";
        for (const auto& part : cmd) std::cout << " " << part;
        std::cout << "\n";
        return 0;
    }
};

// ============================================================
// Container (Prototype — created from image)
// ============================================================

class Container {
    std::string containerId_;
    std::shared_ptr<DockerImage> image_;
    std::shared_ptr<ImageLayer> writableLayer_;
    ContainerState state_{ContainerState::CREATED};
    NamespaceConfig nsConfig_;
    CgroupConfig cgroupConfig_;
    NetworkConfig netConfig_;
    std::vector<std::shared_ptr<Volume>> volumes_;
    std::shared_ptr<Network> network_;
    int pid_{-1};

public:
    Container(std::string containerId, std::shared_ptr<DockerImage> image,
              NamespaceConfig nsConfig, CgroupConfig cgroupConfig)
        : containerId_(std::move(containerId)), image_(std::move(image))
        , nsConfig_(std::move(nsConfig)), cgroupConfig_(std::move(cgroupConfig))
        , writableLayer_(std::make_shared<ImageLayer>(
              containerId_ + "-rw", containerId_ + "-rw-hash", 0, "/tmp/" + containerId_ + "/diff")) {}

    static std::unique_ptr<Container> createFromImage(
            std::shared_ptr<DockerImage> image,
            const NamespaceConfig& nsCfg,
            const CgroupConfig& cgCfg) {
        auto id = "c" + std::to_string(std::chrono::system_clock::now().time_since_epoch().count());
        return std::make_unique<Container>(id, std::move(image), nsCfg, cgCfg);
    }

    void setNetwork(std::shared_ptr<Network> net) { network_ = std::move(net); }
    void addVolume(std::shared_ptr<Volume> vol) { volumes_.push_back(std::move(vol)); }

    const std::string& getId() const { return containerId_; }
    ContainerState getState() const { return state_; }

    void create() {
        std::cout << "[Container " << containerId_ << "] Create from image "
                  << image_->getImageId() << " (" << image_->getLayerCount() << " layers)\n";
        auto& rt = ContainerRuntime::getInstance();
        rt.createNamespaces(nsConfig_);
        rt.applyCgroups(cgroupConfig_);
        auto layers = image_->getLayers();
        if (!layers.empty()) {
            rt.mountRootfs(layers.back(), writableLayer_);
        }
        if (network_) network_->connect(containerId_);
        for (auto& vol : volumes_) vol->mount("/data");
        state_ = ContainerState::CREATED;
    }

    void start() {
        if (state_ != ContainerState::CREATED) {
            throw std::runtime_error("Can only start from CREATED state");
        }
        std::cout << "[Container " << containerId_ << "] Start — PID allocated\n";
        pid_ = 42; // simplified PID allocation
        state_ = ContainerState::RUNNING;
    }

    void stop() {
        if (state_ != ContainerState::RUNNING) {
            throw std::runtime_error("Can only stop RUNNING container");
        }
        std::cout << "[Container " << containerId_ << "] Stop\n";
        state_ = ContainerState::STOPPED;
    }

    void pause() {
        if (state_ != ContainerState::RUNNING) {
            throw std::runtime_error("Can only pause RUNNING container");
        }
        std::cout << "[Container " << containerId_ << "] Pause\n";
        state_ = ContainerState::PAUSED;
    }

    void unpause() {
        if (state_ != ContainerState::PAUSED) {
            throw std::runtime_error("Can only unpause PAUSED container");
        }
        std::cout << "[Container " << containerId_ << "] Unpause\n";
        state_ = ContainerState::RUNNING;
    }

    int exec(const std::vector<std::string>& cmd) {
        if (state_ != ContainerState::RUNNING) {
            throw std::runtime_error("Container not running");
        }
        return ContainerRuntime::getInstance().execInContainer(pid_, cmd);
    }

    void remove() {
        if (network_) network_->disconnect(containerId_);
        for (auto& vol : volumes_) vol->unmount();
        std::cout << "[Container " << containerId_ << "] Remove\n";
        state_ = ContainerState::REMOVED;
    }
};

// ============================================================
// Registry (Proxy with caching)
// ============================================================

class RegistryProxy {
    std::string registryUrl_;
    std::map<std::string, std::shared_ptr<ImageLayer>> layerCache_;
    std::map<std::string, std::shared_ptr<DockerImage>> manifestCache_;
public:
    explicit RegistryProxy(std::string registryUrl) : registryUrl_(std::move(registryUrl)) {}

    std::shared_ptr<ImageLayer> pullLayer(const std::string& layerHash) {
        auto it = layerCache_.find(layerHash);
        if (it != layerCache_.end()) {
            std::cout << "[Registry] Cache HIT for layer " << layerHash << "\n";
            return it->second;
        }
        std::cout << "[Registry] Pull layer " << layerHash << " from " << registryUrl_ << "\n";
        auto layer = std::make_shared<ImageLayer>(layerHash, layerHash, 1024,
                                                   "/layers/" + layerHash);
        layerCache_[layerHash] = layer;
        return layer;
    }

    void pushLayer(const std::shared_ptr<ImageLayer>& layer) {
        std::cout << "[Registry] Push layer " << layer->getLayerId() << " to " << registryUrl_ << "\n";
        layerCache_[layer->getContentHash()] = layer;
    }

    std::shared_ptr<DockerImage> pullImage(const std::string& repo, const std::string& tag) {
        auto key = repo + ":" + tag;
        auto it = manifestCache_.find(key);
        if (it != manifestCache_.end()) return it->second;

        std::cout << "[Registry] Pull manifest for " << key << "\n";
        auto image = std::make_shared<DockerImage>("img-" + key, repo, tag);
        // Simulate pulling layers
        for (int i = 3; i > 0; --i) {
            auto layer = pullLayer("layer-" + std::to_string(i));
            if (i == 3) image->setTopLayer(layer);
            else {
                // chain: top layer wraps previous
                image->setTopLayer(std::make_shared<ImageLayer>(
                    "layer-" + std::to_string(i), "hash-" + std::to_string(i),
                    512, "/layers/layer-" + std::to_string(i), layer));
            }
        }
        manifestCache_[key] = image;
        return image;
    }
};

// ============================================================
// Docker Daemon (Singleton — orchestrator)
// ============================================================

class DockerDaemon {
    std::map<std::string, std::shared_ptr<DockerImage>> images_;
    std::map<std::string, std::unique_ptr<Container>> containers_;
    std::unique_ptr<RegistryProxy> registry_;
    std::mutex mtx_;
    int nextBuildId_{1};

    DockerDaemon() : registry_(std::make_unique<RegistryProxy>("https://registry.docker.io")) {}
public:
    static DockerDaemon& getInstance() {
        static DockerDaemon instance;
        return instance;
    }

    std::shared_ptr<DockerImage> build(const std::vector<std::string>& dockerfileLines,
                                        const std::map<std::string, std::string>& buildArgs) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto image = std::make_shared<DockerImage>("img-build-" + std::to_string(nextBuildId_++));
        std::shared_ptr<ImageLayer> currentLayer;

        for (const auto& line : dockerfileLines) {
            std::cout << "[Build] Processing: " << line << "\n";
            if (line.rfind("FROM ", 0) == 0) {
                auto parts = split(line.substr(5));
                auto base = registry_->pullImage(parts[0], parts.size() > 1 ? parts[1] : "latest");
                currentLayer = base->getTopLayer();
                image->setTopLayer(currentLayer);
                // Copy config from base
                image->setEntrypoint(base->getTopLayer() ?
                    std::vector<std::string>{"/bin/sh"} : std::vector<std::string>{});
            }
            else if (line.rfind("RUN ", 0) == 0) {
                auto newLayer = std::make_shared<ImageLayer>(
                    "layer-" + std::to_string(nextBuildId_),
                    "hash-run-" + std::to_string(nextBuildId_),
                    2048, "/tmp/build/" + std::to_string(nextBuildId_),
                    currentLayer);
                std::cout << "[Build] Execute: " << line.substr(4) << "\n";
                currentLayer = newLayer;
                image->setTopLayer(newLayer);
            }
            else if (line.rfind("COPY ", 0) == 0) {
                // COPY <src> <dst>
                auto newLayer = std::make_shared<ImageLayer>(
                    "layer-" + std::to_string(nextBuildId_),
                    "hash-copy-" + std::to_string(nextBuildId_),
                    512, "/tmp/build/" + std::to_string(nextBuildId_),
                    currentLayer);
                auto args = split(line.substr(5));
                std::cout << "[Build] COPY " << args[0] << " -> " << args[1] << "\n";
                currentLayer = newLayer;
                image->setTopLayer(newLayer);
            }
            else if (line.rfind("CMD ", 0) == 0) {
                auto args = split(line.substr(4));
                image->setCmd(args);
                std::cout << "[Build] Set CMD:";
                for (const auto& a : args) std::cout << " " << a;
                std::cout << "\n";
            }
            else if (line.rfind("ENV ", 0) == 0) {
                auto eqPos = line.find('=', 4);
                if (eqPos != std::string::npos) {
                    auto key = line.substr(4, eqPos - 4);
                    auto val = line.substr(eqPos + 1);
                    image->addConfig("ENV_" + key, val);
                }
            }
            else if (line.rfind("EXPOSE ", 0) == 0) {
                image->addExposedPort(std::stoi(line.substr(7)));
            }
        }

        images_[image->getImageId()] = image;
        std::cout << "[Build] Image " << image->getImageId()
                  << " created with " << image->getLayerCount() << " layers\n";
        return image;
    }

    std::unique_ptr<Container> createContainer(std::shared_ptr<DockerImage> image,
                                                const NamespaceConfig& nsCfg,
                                                const CgroupConfig& cgCfg) {
        auto container = Container::createFromImage(std::move(image), nsCfg, cgCfg);
        container->setNetwork(std::make_shared<BridgeNetwork>());
        container->addVolume(std::make_shared<Volume>("vol-data", "/var/lib/docker/volumes/data"));

        std::lock_guard<std::mutex> lock(mtx_);
        auto id = container->getId();
        containers_[id] = std::move(container);
        return std::make_unique<Container>(*containers_[id]); // return copy
    }

    std::shared_ptr<DockerImage> pullImage(const std::string& repo, const std::string& tag) {
        auto image = registry_->pullImage(repo, tag);
        std::lock_guard<std::mutex> lock(mtx_);
        images_[image->getImageId()] = image;
        return image;
    }

    void pushImage(const std::string& repo, const std::string& imageId) {
        std::lock_guard<std::mutex> lock(mtx_);
        auto it = images_.find(imageId);
        if (it == images_.end()) throw std::runtime_error("Image not found: " + imageId);
        registry_->pushLayer(it->second->getTopLayer());
        std::cout << "[Daemon] Pushed " << imageId << " to " << repo << "\n";
    }

private:
    static std::vector<std::string> split(const std::string& s) {
        std::istringstream iss(s);
        std::vector<std::string> parts;
        std::string part;
        while (iss >> part) parts.push_back(part);
        return parts;
    }
};

// ============================================================
// Usage Example
// ============================================================

int main() {
    auto& daemon = DockerDaemon::getInstance();

    // Build an image from a Dockerfile
    auto image = daemon.build({
        "FROM ubuntu:22.04",
        "RUN apt-get update && apt-get install -y nginx",
        "COPY index.html /var/www/html/",
        "CMD nginx -g daemon off;",
        "EXPOSE 80",
        "ENV NGINX_VERSION=1.24"
    }, {});

    // Pull an image from registry
    auto pulled = daemon.pullImage("nginx", "latest");

    // Create and run a container
    NamespaceConfig ns;
    CgroupConfig cg;
    cg.memoryLimitBytes = 512 * 1024 * 1024; // 512MB
    cg.cpuShares = 512;

    auto container = daemon.createContainer(pulled, ns, cg);
    container->create();
    container->start();
    container->exec({"nginx", "-t"});
    container->stop();
    container->remove();

    return 0;
}
```

### JavaScript (ES6+)

```javascript
// ============================================================
// Image Layer (Composite)
// ============================================================

class ImageLayer {
    constructor(layerId, contentHash, sizeBytes, diffPath, parent = null) {
        this.layerId = layerId;
        this.contentHash = contentHash;
        this.sizeBytes = sizeBytes;
        this.diffPath = diffPath;
        this.parent = parent;
    }

    getAncestry() {
        const layers = [];
        let current = this.parent;
        while (current) {
            layers.push(current);
            current = current.parent;
        }
        return layers;
    }

    getTotalSize() {
        let total = this.sizeBytes;
        if (this.parent) total += this.parent.getTotalSize();
        return total;
    }
}

// ============================================================
// Docker Image
// ============================================================

class DockerImage {
    constructor(imageId, repository = '', tag = 'latest') {
        this.imageId = imageId;
        this.repository = repository;
        this.tag = tag;
        this.topLayer = null;
        this.config = new Map();
        this.entrypoint = [];
        this.cmd = [];
        this.env = new Map();
        this.exposedPorts = [];
    }

    getLayers() {
        if (!this.topLayer) return [];
        const layers = [];
        let current = this.topLayer;
        while (current) {
            layers.unshift(current);
            current = current.parent;
        }
        return layers;
    }

    getLayerCount() {
        let count = 0;
        let current = this.topLayer;
        while (current) { count++; current = current.parent; }
        return count;
    }
}

// ============================================================
// Network Strategy
// ============================================================

class Network {
    connect(containerId) { throw new Error('Not implemented'); }
    disconnect(containerId) { throw new Error('Not implemented'); }
}

class BridgeNetwork extends Network {
    constructor() {
        super();
        this.gateway = '172.17.0.1';
        this.subnet = '172.17.0.0/16';
        this.bridgeName = 'docker0';
    }

    getName() { return 'bridge'; }
    connect(containerId) {
        console.log(`[Bridge] Attach ${containerId} to ${this.bridgeName} (${this.subnet})`);
    }
    disconnect(containerId) {
        console.log(`[Bridge] Detach ${containerId} from ${this.bridgeName}`);
    }
}

class HostNetwork extends Network {
    getName() { return 'host'; }
    connect(containerId) {
        console.log(`[Host] Share host network stack with ${containerId}`);
    }
    disconnect(containerId) {
        console.log(`[Host] Detach ${containerId} from host network`);
    }
}

class OverlayNetwork extends Network {
    constructor() {
        super();
        this.vxlanId = '1';
        this.subnet = '10.0.0.0/24';
    }

    getName() { return 'overlay'; }
    connect(containerId) {
        console.log(`[Overlay] Attach ${containerId} to VXLAN ${this.vxlanId} (${this.subnet})`);
    }
    disconnect(containerId) {
        console.log(`[Overlay] Detach ${containerId} from VXLAN ${this.vxlanId}`);
    }
}

// ============================================================
// Volume
// ============================================================

class Volume {
    constructor(volumeId, mountPoint, driver = 'local') {
        this.volumeId = volumeId;
        this.mountPoint = mountPoint;
        this.driver = driver;
    }

    mount(containerPath) {
        console.log(`[Volume] Mount ${this.volumeId} at ${containerPath} (driver: ${this.driver})`);
    }

    unmount() {
        console.log(`[Volume] Unmount ${this.volumeId}`);
    }
}

// ============================================================
// Container (Prototype)
// ============================================================

const ContainerState = Object.freeze({
    CREATED: 'created',
    RUNNING: 'running',
    PAUSED: 'paused',
    STOPPED: 'stopped',
    REMOVED: 'removed'
});

class Container {
    constructor(containerId, image, nsConfig, cgroupConfig) {
        this.containerId = containerId;
        this.image = image;
        this.writableLayer = new ImageLayer(
            `${containerId}-rw`, `${containerId}-rw-hash`, 0,
            `/tmp/${containerId}/diff`
        );
        this.state = ContainerState.CREATED;
        this.nsConfig = nsConfig;
        this.cgroupConfig = cgroupConfig;
        this.netConfig = {};
        this.volumes = [];
        this.network = null;
        this.pid = -1;
    }

    static createFromImage(image, nsConfig, cgroupConfig) {
        const id = `c${Date.now()}-${Math.random().toString(36).slice(2, 8)}`;
        return new Container(id, image, nsConfig, cgroupConfig);
    }

    setNetwork(network) { this.network = network; }
    addVolume(volume) { this.volumes.push(volume); }

    create() {
        console.log(`[Container ${this.containerId}] Create from image ${this.image.imageId} (${this.image.getLayerCount()} layers)`);
        const rt = ContainerRuntime.getInstance();
        rt.createNamespaces(this.nsConfig);
        rt.applyCgroups(this.cgroupConfig);
        const layers = this.image.getLayers();
        if (layers.length > 0) {
            rt.mountRootfs(layers[layers.length - 1], this.writableLayer);
        }
        if (this.network) this.network.connect(this.containerId);
        for (const vol of this.volumes) vol.mount('/data');
        this.state = ContainerState.CREATED;
    }

    start() {
        if (this.state !== ContainerState.CREATED) {
            throw new Error('Can only start from CREATED state');
        }
        console.log(`[Container ${this.containerId}] Start — PID allocated`);
        this.pid = 42;
        this.state = ContainerState.RUNNING;
    }

    stop() {
        if (this.state !== ContainerState.RUNNING) {
            throw new Error('Can only stop RUNNING container');
        }
        console.log(`[Container ${this.containerId}] Stop`);
        this.state = ContainerState.STOPPED;
    }

    pause() {
        if (this.state !== ContainerState.RUNNING) {
            throw new Error('Can only pause RUNNING container');
        }
        console.log(`[Container ${this.containerId}] Pause`);
        this.state = ContainerState.PAUSED;
    }

    unpause() {
        if (this.state !== ContainerState.PAUSED) {
            throw new Error('Can only unpause PAUSED container');
        }
        console.log(`[Container ${this.containerId}] Unpause`);
        this.state = ContainerState.RUNNING;
    }

    exec(cmd) {
        if (this.state !== ContainerState.RUNNING) {
            throw new Error('Container not running');
        }
        return ContainerRuntime.getInstance().execInContainer(this.pid, cmd);
    }

    remove() {
        if (this.network) this.network.disconnect(this.containerId);
        for (const vol of this.volumes) vol.unmount();
        console.log(`[Container ${this.containerId}] Remove`);
        this.state = ContainerState.REMOVED;
    }
}

// ============================================================
// Container Runtime (Singleton)
// ============================================================

class ContainerRuntime {
    constructor() {}

    static getInstance() {
        if (!ContainerRuntime._instance) {
            ContainerRuntime._instance = new ContainerRuntime();
        }
        return ContainerRuntime._instance;
    }

    createNamespaces(cfg) {
        const parts = [];
        if (cfg.pid) parts.push('PID');
        if (cfg.network) parts.push('NET');
        if (cfg.mount) parts.push('MNT');
        if (cfg.user) parts.push('USER');
        if (cfg.uts) parts.push('UTS');
        console.log(`[Runtime] Creating namespaces: ${parts.join(' ')}`);
    }

    applyCgroups(cfg) {
        console.log(`[Runtime] Cgroups: cpu=${cfg.cpuShares} mem=${cfg.memoryLimitBytes || 'unlimited'} blkio=${cfg.blockIoWeight}`);
    }

    mountRootfs(topLayer, writableLayer) {
        console.log(`[Runtime] Mount UnionFS: ${writableLayer.layerId} (rw) on top of ${topLayer.layerId} (ro)`);
    }

    execInContainer(pid, cmd) {
        console.log(`[Runtime] exec in PID ${pid}: ${cmd.join(' ')}`);
        return 0;
    }
}

// ============================================================
// Registry Proxy
// ============================================================

class RegistryProxy {
    constructor(registryUrl) {
        this.registryUrl = registryUrl;
        this.layerCache = new Map();
        this.manifestCache = new Map();
    }

    pullLayer(layerHash) {
        if (this.layerCache.has(layerHash)) {
            console.log(`[Registry] Cache HIT for layer ${layerHash}`);
            return this.layerCache.get(layerHash);
        }
        console.log(`[Registry] Pull layer ${layerHash} from ${this.registryUrl}`);
        const layer = new ImageLayer(layerHash, layerHash, 1024, `/layers/${layerHash}`);
        this.layerCache.set(layerHash, layer);
        return layer;
    }

    pushLayer(layer) {
        console.log(`[Registry] Push layer ${layer.layerId} to ${this.registryUrl}`);
        this.layerCache.set(layer.contentHash, layer);
    }

    pullImage(repo, tag) {
        const key = `${repo}:${tag}`;
        if (this.manifestCache.has(key)) return this.manifestCache.get(key);

        console.log(`[Registry] Pull manifest for ${key}`);
        const image = new DockerImage(`img-${key}`, repo, tag);
        let currentLayer = null;
        for (let i = 3; i > 0; i--) {
            const layer = this.pullLayer(`layer-${i}`);
            if (i === 3) {
                image.topLayer = layer;
                currentLayer = layer;
            } else {
                const newLayer = new ImageLayer(`layer-${i}`, `hash-${i}`, 512, `/layers/layer-${i}`, currentLayer);
                image.topLayer = newLayer;
                currentLayer = newLayer;
            }
        }
        this.manifestCache.set(key, image);
        return image;
    }
}

// ============================================================
// Docker Daemon (Singleton)
// ============================================================

class DockerDaemon {
    constructor() {
        this.images = new Map();
        this.containers = new Map();
        this.registry = new RegistryProxy('https://registry.docker.io');
        this.nextBuildId = 1;
    }

    static getInstance() {
        if (!DockerDaemon._instance) {
            DockerDaemon._instance = new DockerDaemon();
        }
        return DockerDaemon._instance;
    }

    build(dockerfileLines, buildArgs) {
        const image = new DockerImage(`img-build-${this.nextBuildId++}`);
        let currentLayer = null;

        for (const line of dockerfileLines) {
            console.log(`[Build] Processing: ${line}`);
            if (line.startsWith('FROM ')) {
                const parts = line.slice(5).trim().split(/\s+/);
                const [repo, tag = 'latest'] = parts;
                const base = this.registry.pullImage(repo, tag);
                currentLayer = base.topLayer;
                image.topLayer = currentLayer;
            } else if (line.startsWith('RUN ')) {
                const newLayer = new ImageLayer(
                    `layer-${this.nextBuildId}`,
                    `hash-run-${this.nextBuildId}`,
                    2048, `/tmp/build/${this.nextBuildId}`,
                    currentLayer
                );
                console.log(`[Build] Execute: ${line.slice(4)}`);
                currentLayer = newLayer;
                image.topLayer = newLayer;
            } else if (line.startsWith('COPY ')) {
                const args = line.slice(5).trim().split(/\s+/);
                const newLayer = new ImageLayer(
                    `layer-${this.nextBuildId}`,
                    `hash-copy-${this.nextBuildId}`,
                    512, `/tmp/build/${this.nextBuildId}`,
                    currentLayer
                );
                console.log(`[Build] COPY ${args[0]} -> ${args[1]}`);
                currentLayer = newLayer;
                image.topLayer = newLayer;
            } else if (line.startsWith('CMD ')) {
                const args = line.slice(4).trim().split(/\s+/);
                image.cmd = args;
                console.log(`[Build] Set CMD: ${args.join(' ')}`);
            } else if (line.startsWith('EXPOSE ')) {
                image.exposedPorts.push(parseInt(line.slice(7), 10));
            }
        }

        this.images.set(image.imageId, image);
        console.log(`[Build] Image ${image.imageId} created with ${image.getLayerCount()} layers`);
        return image;
    }

    pullImage(repo, tag) {
        const image = this.registry.pullImage(repo, tag);
        this.images.set(image.imageId, image);
        return image;
    }

    createContainer(image, nsConfig, cgroupConfig) {
        const container = Container.createFromImage(image, nsConfig, cgroupConfig);
        container.setNetwork(new BridgeNetwork());
        container.addVolume(new Volume('vol-data', '/var/lib/docker/volumes/data'));
        this.containers.set(container.containerId, container);
        return container;
    }
}

// ============================================================
// Usage Example
// ============================================================

const daemon = DockerDaemon.getInstance();

const image = daemon.build([
    'FROM ubuntu:22.04',
    'RUN apt-get update && apt-get install -y nginx',
    'COPY index.html /var/www/html/',
    'CMD nginx -g daemon off;',
    'EXPOSE 80',
], {});

const pulled = daemon.pullImage('nginx', 'latest');

const container = daemon.createContainer(pulled, { pid: true, network: true, mount: true, user: false, uts: true, ipc: false },
    { cpuShares: 512, memoryLimitBytes: 512 * 1024 * 1024, blockIoWeight: 500, pidsLimit: 0 });

container.create();
container.start();
container.exec(['nginx', '-t']);
container.stop();
container.remove();
```

### TypeScript

```typescript
// ============================================================
// Domain Types
// ============================================================

enum ContainerState { CREATED, RUNNING, PAUSED, STOPPED, REMOVED }

const STATE_LABELS: Record<ContainerState, string> = {
    [ContainerState.CREATED]: 'created',
    [ContainerState.RUNNING]: 'running',
    [ContainerState.PAUSED]: 'paused',
    [ContainerState.STOPPED]: 'stopped',
    [ContainerState.REMOVED]: 'removed',
};

interface NamespaceConfig {
    pid: boolean;
    network: boolean;
    mount: boolean;
    user: boolean;
    uts: boolean;
    ipc: boolean;
}

interface CgroupConfig {
    cpuShares: number;
    memoryLimitBytes: number;
    memorySwapBytes: number;
    blockIoWeight: number;
    pidsLimit: number;
}

// ============================================================
// Image Layer (Composite)
// ============================================================

class ImageLayer {
    constructor(
        public readonly layerId: string,
        public readonly contentHash: string,
        public readonly sizeBytes: number,
        public readonly diffPath: string,
        public readonly parent: ImageLayer | null = null
    ) {}

    getAncestry(): ImageLayer[] {
        const layers: ImageLayer[] = [];
        let current = this.parent;
        while (current) {
            layers.push(current);
            current = current.parent;
        }
        return layers;
    }

    getTotalSize(): number {
        let total = this.sizeBytes;
        if (this.parent) total += this.parent.getTotalSize();
        return total;
    }
}

// ============================================================
// Docker Image
// ============================================================

class DockerImage {
    public topLayer: ImageLayer | null = null;
    public config: Map<string, string> = new Map();
    public entrypoint: string[] = [];
    public cmd: string[] = [];
    public env: Map<string, string> = new Map();
    public exposedPorts: number[] = [];

    constructor(
        public readonly imageId: string,
        public readonly repository: string = '',
        public readonly tag: string = 'latest'
    ) {}

    getLayers(): ImageLayer[] {
        if (!this.topLayer) return [];
        const layers: ImageLayer[] = [];
        let current: ImageLayer | null = this.topLayer;
        while (current) {
            layers.unshift(current);
            current = current.parent;
        }
        return layers;
    }

    getLayerCount(): number {
        let count = 0;
        let current = this.topLayer;
        while (current) { count++; current = current.parent; }
        return count;
    }
}

// ============================================================
// Network (Strategy)
// ============================================================

interface Network {
    getName(): string;
    connect(containerId: string): void;
    disconnect(containerId: string): void;
}

class BridgeNetwork implements Network {
    readonly gateway = '172.17.0.1';
    readonly subnet = '172.17.0.0/16';
    readonly bridgeName = 'docker0';

    getName(): string { return 'bridge'; }
    connect(containerId: string): void {
        console.log(`[Bridge] Attach ${containerId} to ${this.bridgeName} (${this.subnet})`);
    }
    disconnect(containerId: string): void {
        console.log(`[Bridge] Detach ${containerId} from ${this.bridgeName}`);
    }
}

class HostNetwork implements Network {
    getName(): string { return 'host'; }
    connect(containerId: string): void {
        console.log(`[Host] Share host network stack with ${containerId}`);
    }
    disconnect(containerId: string): void {
        console.log(`[Host] Detach ${containerId} from host network`);
    }
}

class OverlayNetwork implements Network {
    readonly vxlanId = '1';
    readonly subnet = '10.0.0.0/24';

    getName(): string { return 'overlay'; }
    connect(containerId: string): void {
        console.log(`[Overlay] Attach ${containerId} to VXLAN ${this.vxlanId} (${this.subnet})`);
    }
    disconnect(containerId: string): void {
        console.log(`[Overlay] Detach ${containerId} from VXLAN ${this.vxlanId}`);
    }
}

// ============================================================
// Volume
// ============================================================

class Volume {
    constructor(
        public readonly volumeId: string,
        public readonly mountPoint: string,
        public readonly driver: string = 'local'
    ) {}

    mount(containerPath: string): void {
        console.log(`[Volume] Mount ${this.volumeId} at ${containerPath} (driver: ${this.driver})`);
    }

    unmount(): void {
        console.log(`[Volume] Unmount ${this.volumeId}`);
    }
}

// ============================================================
// Container (Prototype)
// ============================================================

class Container {
    public readonly writableLayer: ImageLayer;
    public state: ContainerState = ContainerState.CREATED;
    public network: Network | null = null;
    public volumes: Volume[] = [];
    public pid: number = -1;

    private constructor(
        public readonly containerId: string,
        public readonly image: DockerImage,
        public readonly nsConfig: NamespaceConfig,
        public readonly cgroupConfig: CgroupConfig
    ) {
        this.writableLayer = new ImageLayer(
            `${containerId}-rw`, `${containerId}-rw-hash`, 0,
            `/tmp/${containerId}/diff`
        );
    }

    static createFromImage(
        image: DockerImage,
        nsConfig: NamespaceConfig,
        cgroupConfig: CgroupConfig
    ): Container {
        const id = `c${Date.now()}-${Math.random().toString(36).slice(2, 8)}`;
        return new Container(id, image, nsConfig, cgroupConfig);
    }

    setNetwork(net: Network): void { this.network = net; }
    addVolume(vol: Volume): void { this.volumes.push(vol); }

    create(): void {
        console.log(`[Container ${this.containerId}] Create from image ${this.image.imageId} (${this.image.getLayerCount()} layers)`);
        const rt = ContainerRuntime.getInstance();
        rt.createNamespaces(this.nsConfig);
        rt.applyCgroups(this.cgroupConfig);
        const layers = this.image.getLayers();
        if (layers.length > 0) {
            rt.mountRootfs(layers[layers.length - 1], this.writableLayer);
        }
        if (this.network) this.network.connect(this.containerId);
        for (const vol of this.volumes) vol.mount('/data');
        this.state = ContainerState.CREATED;
    }

    start(): void {
        if (this.state !== ContainerState.CREATED) {
            throw new Error('Can only start from CREATED state');
        }
        console.log(`[Container ${this.containerId}] Start — PID allocated`);
        this.pid = 42;
        this.state = ContainerState.RUNNING;
    }

    stop(): void {
        if (this.state !== ContainerState.RUNNING) {
            throw new Error('Can only stop RUNNING container');
        }
        console.log(`[Container ${this.containerId}] Stop`);
        this.state = ContainerState.STOPPED;
    }

    pause(): void {
        if (this.state !== ContainerState.RUNNING) {
            throw new Error('Can only pause RUNNING container');
        }
        console.log(`[Container ${this.containerId}] Pause`);
        this.state = ContainerState.PAUSED;
    }

    unpause(): void {
        if (this.state !== ContainerState.PAUSED) {
            throw new Error('Can only unpause PAUSED container');
        }
        console.log(`[Container ${this.containerId}] Unpause`);
        this.state = ContainerState.RUNNING;
    }

    exec(cmd: string[]): number {
        if (this.state !== ContainerState.RUNNING) {
            throw new Error('Container not running');
        }
        return ContainerRuntime.getInstance().execInContainer(this.pid, cmd);
    }

    remove(): void {
        if (this.network) this.network.disconnect(this.containerId);
        for (const vol of this.volumes) vol.unmount();
        console.log(`[Container ${this.containerId}] Remove`);
        this.state = ContainerState.REMOVED;
    }
}

// ============================================================
// Container Runtime (Singleton)
// ============================================================

class ContainerRuntime {
    private static _instance: ContainerRuntime;
    private constructor() {}

    static getInstance(): ContainerRuntime {
        if (!ContainerRuntime._instance) {
            ContainerRuntime._instance = new ContainerRuntime();
        }
        return ContainerRuntime._instance;
    }

    createNamespaces(cfg: NamespaceConfig): void {
        const parts: string[] = [];
        if (cfg.pid) parts.push('PID');
        if (cfg.network) parts.push('NET');
        if (cfg.mount) parts.push('MNT');
        if (cfg.user) parts.push('USER');
        if (cfg.uts) parts.push('UTS');
        console.log(`[Runtime] Creating namespaces: ${parts.join(' ')}`);
    }

    applyCgroups(cfg: CgroupConfig): void {
        console.log(`[Runtime] Cgroups: cpu=${cfg.cpuShares} mem=${cfg.memoryLimitBytes || 'unlimited'} blkio=${cfg.blockIoWeight}`);
    }

    mountRootfs(topLayer: ImageLayer, writableLayer: ImageLayer): void {
        console.log(`[Runtime] Mount UnionFS: ${writableLayer.layerId} (rw) on top of ${topLayer.layerId} (ro)`);
    }

    execInContainer(pid: number, cmd: string[]): number {
        console.log(`[Runtime] exec in PID ${pid}: ${cmd.join(' ')}`);
        return 0;
    }
}

// ============================================================
// Registry Proxy
// ============================================================

class RegistryProxy {
    private layerCache: Map<string, ImageLayer> = new Map();
    private manifestCache: Map<string, DockerImage> = new Map();

    constructor(private registryUrl: string) {}

    pullLayer(layerHash: string): ImageLayer {
        const cached = this.layerCache.get(layerHash);
        if (cached) {
            console.log(`[Registry] Cache HIT for layer ${layerHash}`);
            return cached;
        }
        console.log(`[Registry] Pull layer ${layerHash} from ${this.registryUrl}`);
        const layer = new ImageLayer(layerHash, layerHash, 1024, `/layers/${layerHash}`);
        this.layerCache.set(layerHash, layer);
        return layer;
    }

    pushLayer(layer: ImageLayer): void {
        console.log(`[Registry] Push layer ${layer.layerId} to ${this.registryUrl}`);
        this.layerCache.set(layer.contentHash, layer);
    }

    pullImage(repo: string, tag: string): DockerImage {
        const key = `${repo}:${tag}`;
        const cached = this.manifestCache.get(key);
        if (cached) return cached;

        console.log(`[Registry] Pull manifest for ${key}`);
        const image = new DockerImage(`img-${key}`, repo, tag);
        let currentLayer: ImageLayer | null = null;
        for (let i = 3; i > 0; i--) {
            const layer = this.pullLayer(`layer-${i}`);
            if (i === 3) {
                image.topLayer = layer;
                currentLayer = layer;
            } else {
                const newLayer = new ImageLayer(`layer-${i}`, `hash-${i}`, 512, `/layers/layer-${i}`, currentLayer!);
                image.topLayer = newLayer;
                currentLayer = newLayer;
            }
        }
        this.manifestCache.set(key, image);
        return image;
    }
}

// ============================================================
// Docker Daemon (Singleton)
// ============================================================

class DockerDaemon {
    private static _instance: DockerDaemon;
    private images: Map<string, DockerImage> = new Map();
    private containers: Map<string, Container> = new Map();
    private registry: RegistryProxy;
    private nextBuildId = 1;

    private constructor() {
        this.registry = new RegistryProxy('https://registry.docker.io');
    }

    static getInstance(): DockerDaemon {
        if (!DockerDaemon._instance) {
            DockerDaemon._instance = new DockerDaemon();
        }
        return DockerDaemon._instance;
    }

    build(dockerfileLines: string[], _buildArgs: Record<string, string>): DockerImage {
        const image = new DockerImage(`img-build-${this.nextBuildId++}`);
        let currentLayer: ImageLayer | null = null;

        for (const line of dockerfileLines) {
            console.log(`[Build] Processing: ${line}`);
            if (line.startsWith('FROM ')) {
                const parts = line.slice(5).trim().split(/\s+/);
                const repo = parts[0];
                const tag = parts[1] || 'latest';
                const base = this.registry.pullImage(repo, tag);
                currentLayer = base.topLayer;
                image.topLayer = currentLayer;
            } else if (line.startsWith('RUN ')) {
                const newLayer = new ImageLayer(
                    `layer-${this.nextBuildId}`,
                    `hash-run-${this.nextBuildId}`,
                    2048, `/tmp/build/${this.nextBuildId}`,
                    currentLayer
                );
                console.log(`[Build] Execute: ${line.slice(4)}`);
                currentLayer = newLayer;
                image.topLayer = newLayer;
            } else if (line.startsWith('COPY ')) {
                const args = line.slice(5).trim().split(/\s+/);
                const newLayer = new ImageLayer(
                    `layer-${this.nextBuildId}`,
                    `hash-copy-${this.nextBuildId}`,
                    512, `/tmp/build/${this.nextBuildId}`,
                    currentLayer
                );
                console.log(`[Build] COPY ${args[0]} -> ${args[1]}`);
                currentLayer = newLayer;
                image.topLayer = newLayer;
            } else if (line.startsWith('CMD ')) {
                const args = line.slice(4).trim().split(/\s+/);
                image.cmd = args;
            } else if (line.startsWith('EXPOSE ')) {
                image.exposedPorts.push(parseInt(line.slice(7), 10));
            }
        }

        this.images.set(image.imageId, image);
        console.log(`[Build] Image ${image.imageId} created with ${image.getLayerCount()} layers`);
        return image;
    }

    pullImage(repo: string, tag: string): DockerImage {
        const image = this.registry.pullImage(repo, tag);
        this.images.set(image.imageId, image);
        return image;
    }

    createContainer(
        image: DockerImage,
        nsConfig: NamespaceConfig,
        cgroupConfig: CgroupConfig
    ): Container {
        const container = Container.createFromImage(image, nsConfig, cgroupConfig);
        container.setNetwork(new BridgeNetwork());
        container.addVolume(new Volume('vol-data', '/var/lib/docker/volumes/data'));
        this.containers.set(container.containerId, container);
        return container;
    }
}
```

## Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Daemon as DockerDaemon
    participant Build as Builder
    participant Registry as RegistryProxy
    participant Runtime as ContainerRuntime
    participant Net as Network (Bridge)
    participant CGroup as Cgroups

    Note over User, CGroup: --- Dockerfile Build ---
    User->>Daemon: build(dockerfileLines, buildArgs)
    Daemon->>Build: new BuildSession

    Build->>Build: FROM ubuntu:22.04
    Build->>Registry: pullImage("ubuntu", "22.04")
    Registry-->>Build: DockerImage (3 layers)
    Build->>Build: cache base layers

    Build->>Build: RUN apt-get install nginx
    Build->>Build: create new ImageLayer (parent=topLayer)
    Build->>Build: execute command, capture diff

    Build->>Build: COPY index.html /var/www/html/
    Build->>Build: create new ImageLayer (parent=previous)

    Build->>Build: CMD nginx -g daemon off;
    Build->>Build: set image.cmd
    Build-->>User: DockerImage (6 layers)

    Note over User, CGroup: --- Container Lifecycle ---
    User->>Daemon: createContainer(image, nsCfg, cgCfg)
    Daemon->>Daemon: Container.createFromImage() [Prototype]
    Daemon->>Container: setNetwork(BridgeNetwork)
    Daemon->>Container: addVolume(Volume)
    Daemon-->>User: Container (CREATED)

    User->>Container: create()
    Container->>Runtime: createNamespaces(PID|NET|MNT|UTS)
    Runtime-->>Container: done
    Container->>Runtime: applyCgroups(cpu=512, mem=512MB)
    Runtime->>CGroup: write cpu.shares, memory.limit_in_bytes
    CGroup-->>Runtime: ok
    Container->>Runtime: mountRootfs(topLayer, writableLayer)
    Runtime->>Runtime: overlay mount / lowerdir=layers / upperdir=diff
    Container->>Net: connect(containerId)
    Net->>Net: iptables NAT + veth pair
    Container->>Volume: mount("/data")
    Container->>Container: state = CREATED

    User->>Container: start()
    Container->>Container: allocate PID
    Container->>Runtime: fork/exec init process in namespaces
    Runtime-->>Container: PID=42
    Container->>Container: state = RUNNING

    User->>Container: exec(["nginx", "-t"])
    Container->>Runtime: execInContainer(pid=42, ["nginx", "-t"])
    Runtime->>Runtime: nsenter into namespaces, exec
    Runtime-->>Container: exit code 0

    User->>Container: stop()
    Container->>Runtime: signal(SIGTERM) to PID 42
    Container->>Container: state = STOPPED

    User->>Container: remove()
    Container->>Net: disconnect()
    Container->>Volume: unmount()
    Container->>Container: state = REMOVED
```

## Extensibility

1. **Storage drivers** — Implement the `StorageDriver` interface for AUFS, OverlayFS, DeviceMapper, or btrfs. The runtime selects the driver at startup based on kernel support.

2. **New network modes** — Implement `Network` interface for macvlan, ipvlan, or custom CNI plugins. The daemon's `NetworkFactory` resolves the network mode string.

3. **Container runtimes** — Replace `ContainerRuntime` with containerd, runC, crun, or gVisor. The daemon depends only on the runtime interface.

4. **Orchestration** — Extend `DockerDaemon` with Swarm/ Kubernetes primitives: service discovery, load balancing, pod scheduling. The singleton daemon becomes one node in a cluster.

5. **Image signing** — Add content trust: `RegistryProxy` verifies layer signatures against a notary service before caching. Extend `ImageLayer` with a `signature` field.

6. **Security profiles** — Add Seccomp, AppArmor, and SELinux profiles to `NamespaceConfig`. The `ContainerRuntime` applies profiles during namespace creation.

7. **Checkpoint/restore** — Implement `checkpoint()` and `restore()` on `Container` using CRIU. The container state machine gains CHECKPOINTED as a transient state.
