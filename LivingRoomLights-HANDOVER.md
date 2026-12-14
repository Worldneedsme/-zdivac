# Living Room Lights: iPhone app + Home Screen widget (BanlanX SP611E)

This handover lets you build a small iPhone app that switches your SP611E LED controller
over Bluetooth, plus a Home Screen widget with **On / Off** buttons (and Dim / Bright / Warm
on the medium size). Tapping the widget runs the command in the background. The app does not open.

You also get Siri: "Turn on Living Room" / "Turn off Living Room".

> **Using Claude Code on your Mac?** Open the project folder in Terminal, start `claude`,
> and say: *"Follow LivingRoomLights-HANDOVER.md to set up this Xcode project"*.
> Otherwise follow the steps by hand below. Everything is copy and paste.

---

## What you need

- A Mac with **Xcode** (free in the Mac App Store, version 15 or newer)
- Your iPhone on **iOS 17 or newer** and a USB cable
- Your Apple ID (free works. The app then has to be re-installed from Xcode every 7 days.
  A paid developer account, $99/year, makes it last a year.)
- **Important:** the SP611E talks to only one app at a time. Swipe the BanlanX app away
  (close it fully) before using this app.

The Bluetooth commands come from the open-source Home Assistant project
[uniled](https://github.com/monty68/uniled), which lists the SP611E
(`custom_components/uniled/lib/ble/banlanx2.py`). This code has not been tested on a real
SP611E or compiled yet, so the first run is the test. If anything fails, copy the error and
send it back to Claude.

---

## Step 1: Create the project

1. Open Xcode → **File → New → Project…** → **iOS → App** → Next.
2. Fill in:
   - Product Name: `LivingRoom`
   - Team: your Apple ID (if it isn't listed: **Xcode → Settings → Accounts → +** and sign in)
   - Organization Identifier: anything, e.g. `com.yourname`
   - Interface: **SwiftUI**, Language: **Swift**, Storage: **None**
3. Save it anywhere (e.g. Desktop).

## Step 2: Settings of the app target

Click the blue **LivingRoom** project at the top left, then the **LivingRoom** target.

1. **General** tab:
   - **Display Name:** `Living Room`
   - **Minimum Deployments:** iOS **17.0**
2. **Info** tab → hover over any row → click **+** and add these two:
   - `Privacy - Bluetooth Always Usage Description` → value: `To switch your living room lights.`
   - `Supports Live Activities` → value: `YES`
3. **Signing & Capabilities** tab → **+ Capability** → **Background Modes** → tick
   **Uses Bluetooth LE accessories**.
4. **Build Settings** tab → search `Default Actor Isolation`.
   If it exists (newer Xcode) and says `MainActor`, change it to **`nonisolated`**.
   If it doesn't exist, skip this. Leave "Swift Language Version" as Swift 5.

## Step 3: Add the widget

1. **File → New → Target…** → **iOS → Widget Extension** → Next.
2. Product Name: `LightsWidget`.
   **Untick** "Include Live Activity", "Include Control" and "Include Configuration App Intent".
3. Finish. If asked "Activate scheme?", click **Activate**.
4. Select the **LightsWidgetExtension** target:
   - **General → Minimum Deployments:** iOS **17.0**
   - **Info** tab: add `Privacy - Bluetooth Always Usage Description` → `To switch your living room lights.`
   - **Build Settings:** same `Default Actor Isolation` → `nonisolated` change as in Step 2 (if present).

## Step 4: Add the code files

In the left sidebar you now have a `LivingRoom` folder and a `LightsWidget` folder.

**Shared files (used by the app AND the widget):**

1. Right-click the `LivingRoom` folder → **New File…** → **Swift File** → name it `LightController`.
   In the save dialog, under **Targets**, tick **both** `LivingRoom` and `LightsWidgetExtension`.
   Replace all its contents with **File A** below.
2. Same again for `LightIntents` → **File B**, also ticking **both** targets.

> If you forgot to tick both: click the file, open the right sidebar (File Inspector),
> and under **Target Membership** tick both.

**App-only files:**

3. Open `ContentView.swift` (already exists) → replace everything with **File C**.
4. New Swift file `LightShortcuts` (tick **only** `LivingRoom`) → **File D**.
5. `LivingRoomApp.swift` (already exists) → replace with **File E**.

**Widget-only files:**

6. Open `LightsWidget/LightsWidget.swift` → replace everything with **File F**.
7. Open `LightsWidget/LightsWidgetBundle.swift` → replace with **File G**.
   (If Xcode created other files in that folder such as `AppIntent.swift`, `LightsWidgetControl.swift`
   or `LightsWidgetLiveActivity.swift`, delete them: right-click → Delete → Move to Trash.)

## Step 5: Run it on your iPhone

1. Plug the iPhone into the Mac and unlock it. Tap **Trust** if asked.
2. At the top of Xcode, pick the **LivingRoom** scheme and your **iPhone** as the device.
3. Press **▶ (Cmd+R)**.
4. First time only, on the iPhone:
   - **Settings → Privacy & Security → Developer Mode → On** (the iPhone restarts).
   - If it says "Untrusted Developer": **Settings → General → VPN & Device Management** →
     tap your Apple ID → **Trust**.
   - Press ▶ again in Xcode.
5. In the app: allow Bluetooth → it searches → tap your controller (it's marked
   "Looks like your controller", usually named something like `SP611E`).
6. Tap **On** / **Off**, try the brightness slider and a color.

## Step 6: Add the widget

Long-press the Home Screen → **Edit → Add Widget** → search **Living Room** → pick small or
medium → **Add Widget**. Tap **On** or **Off**.

For the Action Button or Lock Screen: the Shortcuts app now has "Living Room" actions too.

## If something goes wrong

- **"Couldn't reach the lights"**: be in or near the living room, close the BanlanX app fully,
  then try again. Bluetooth reaches about 10 m.
- **App connects but lights don't react**: your controller's firmware may use different
  commands. Tell Claude what happened.
- **Red errors in Xcode when building**: copy the first error message (and the file name)
  and send it to Claude.
- **App stops opening after 7 days** (free Apple ID): plug in, press ▶ in Xcode again.

---

## File A: `LightController.swift` (targets: LivingRoom + LightsWidgetExtension)

```swift
import CoreBluetooth
import Foundation

/// Bluetooth commands for the BanlanX SP611E (from the open-source uniled project).
/// Service FFE0, write characteristic FFE1.
enum LightCommand {
    static func power(_ on: Bool) -> Data {
        Data([0xA0, 0x62, 0x01, on ? 0x01 : 0x00])
    }

    static func brightness(percent: Int) -> Data {
        Data([0xA0, 0x66, 0x01, level(percent)])
    }

    /// Switches the controller to the "solid color" effect.
    static let solidColorMode = Data([0xA0, 0x63, 0x01, 0xBE])

    static func color(red: UInt8, green: UInt8, blue: UInt8, percent: Int) -> Data {
        Data([0xA0, 0x69, 0x04, red, green, blue, level(percent)])
    }

    static func level(_ percent: Int) -> UInt8 {
        UInt8(max(1, min(255, percent * 255 / 100)))
    }
}

enum LightError: LocalizedError {
    case bluetoothOff
    case bluetoothNotAllowed
    case noControllerChosen
    case controllerNotFound
    case wrongDevice
    case timedOut
    case connectionLost

    var errorDescription: String? {
        switch self {
        case .bluetoothOff:
            return "Bluetooth is off. Turn it on in Control Center."
        case .bluetoothNotAllowed:
            return "Bluetooth isn't allowed. Settings → Living Room → Bluetooth."
        case .noControllerChosen:
            return "Open the Living Room app and choose your controller first."
        case .controllerNotFound:
            return "Couldn't reach the lights. Are you near the living room, and is the BanlanX app closed?"
        case .wrongDevice:
            return "That device isn't a BanlanX controller. Choose another one."
        case .timedOut:
            return "The lights didn't answer. Try again."
        case .connectionLost:
            return "The connection to the lights dropped. Try again."
        }
    }
}

struct FoundLight: Identifiable, Equatable {
    let id: UUID
    let name: String
    let looksLikeBanlanX: Bool
    let signal: Int
}

@MainActor
final class LightController: NSObject, ObservableObject {
    static let shared = LightController()

    static let serviceUUID = CBUUID(string: "FFE0")
    static let writeUUID = CBUUID(string: "FFE1")

    @Published private(set) var found: [FoundLight] = []
    @Published private(set) var isScanning = false
    @Published private(set) var savedName: String?
    @Published private(set) var isBusy = false
    @Published var message = ""

    private enum Keys {
        static let id = "lightID"
        static let name = "lightName"
        static let brightness = "lightBrightness"
    }

    /// Last brightness in percent (1...100), used when setting a color.
    var brightness: Int {
        get {
            let value = UserDefaults.standard.integer(forKey: Keys.brightness)
            return value == 0 ? 100 : value
        }
        set { UserDefaults.standard.set(newValue, forKey: Keys.brightness) }
    }

    private var central: CBCentralManager!
    private var peripheral: CBPeripheral?
    private var writeCharacteristic: CBCharacteristic?
    private var stateWaiters: [CheckedContinuation<Void, Error>] = []
    private var connectWaiter: CheckedContinuation<Void, Error>?
    private var writeWaiter: CheckedContinuation<Void, Error>?
    private var targetID: UUID?
    private var connectCount = 0
    private var writeCount = 0
    private var idleTask: Task<Void, Never>?
    private var lastJob: Task<Void, Error>?

    private override init() {
        super.init()
        savedName = UserDefaults.standard.string(forKey: Keys.name)
        central = CBCentralManager(delegate: self, queue: .main)
    }

    // MARK: - Simple actions

    func setPower(_ on: Bool) async throws {
        try await send([LightCommand.power(on)])
    }

    func setBrightness(_ percent: Int) async throws {
        let clamped = max(1, min(100, percent))
        brightness = clamped
        try await send([LightCommand.power(true), LightCommand.brightness(percent: clamped)])
    }

    func setColor(_ color: LightColor) async throws {
        let (r, g, b) = color.rgb
        try await send([
            LightCommand.power(true),
            LightCommand.solidColorMode,
            LightCommand.color(red: r, green: g, blue: b, percent: brightness),
        ])
    }

    /// Sends commands one after another. Taps are queued so they never overlap.
    func send(_ commands: [Data]) async throws {
        let previous = lastJob
        let job = Task { @MainActor in
            _ = await previous?.result
            try await self.perform(commands)
        }
        lastJob = job
        try await job.value
    }

    private func perform(_ commands: [Data]) async throws {
        isBusy = true
        defer { isBusy = false }
        do {
            try await waitForBluetooth()
            try await ensureConnected()
            for (index, command) in commands.enumerated() {
                try await write(command)
                if index < commands.count - 1 {
                    try await Task.sleep(nanoseconds: 150_000_000)
                }
            }
            message = ""
            scheduleIdleDisconnect()
        } catch {
            message = error.localizedDescription
            throw error
        }
    }

    // MARK: - Choosing the controller

    func startScan() async {
        guard !isScanning else { return }
        found = []
        message = ""
        do {
            try await waitForBluetooth()
        } catch {
            message = error.localizedDescription
            return
        }
        isScanning = true
        central.scanForPeripherals(withServices: nil)
        try? await Task.sleep(nanoseconds: 15_000_000_000)
        if isScanning { stopScan() }
    }

    func stopScan() {
        if central.isScanning { central.stopScan() }
        isScanning = false
    }

    func choose(_ light: FoundLight) {
        stopScan()
        disconnect()
        UserDefaults.standard.set(light.id.uuidString, forKey: Keys.id)
        UserDefaults.standard.set(light.name, forKey: Keys.name)
        savedName = light.name
    }

    func disconnect() {
        idleTask?.cancel()
        if let p = peripheral { central.cancelPeripheralConnection(p) }
        peripheral = nil
        writeCharacteristic = nil
    }

    // MARK: - Bluetooth steps

    private func waitForBluetooth() async throws {
        switch central.state {
        case .poweredOn:
            return
        case .poweredOff, .unsupported:
            throw LightError.bluetoothOff
        case .unauthorized:
            throw LightError.bluetoothNotAllowed
        default:
            try await withCheckedThrowingContinuation { (continuation: CheckedContinuation<Void, Error>) in
                stateWaiters.append(continuation)
                Task { @MainActor in
                    try? await Task.sleep(nanoseconds: 5_000_000_000)
                    self.finishStateWaiters(with: LightError.timedOut)
                }
            }
        }
    }

    private func finishStateWaiters(with error: Error?) {
        let waiters = stateWaiters
        stateWaiters = []
        for waiter in waiters {
            if let error { waiter.resume(throwing: error) } else { waiter.resume() }
        }
    }

    private func ensureConnected() async throws {
        if let p = peripheral, p.state == .connected, writeCharacteristic != nil { return }
        guard let idString = UserDefaults.standard.string(forKey: Keys.id),
              let id = UUID(uuidString: idString) else {
            throw LightError.noControllerChosen
        }
        writeCharacteristic = nil
        connectCount += 1
        let attempt = connectCount
        try await withCheckedThrowingContinuation { (continuation: CheckedContinuation<Void, Error>) in
            connectWaiter = continuation
            targetID = id
            if let known = central.retrievePeripherals(withIdentifiers: [id]).first {
                connect(known)
            } else {
                // Not known to iOS right now: look for it.
                central.scanForPeripherals(withServices: nil)
            }
            Task { @MainActor in
                try? await Task.sleep(nanoseconds: 12_000_000_000)
                if self.connectCount == attempt {
                    self.finishConnect(with: LightError.controllerNotFound)
                }
            }
        }
    }

    private func connect(_ p: CBPeripheral) {
        peripheral = p
        p.delegate = self
        central.connect(p, options: nil)
    }

    private func finishConnect(with error: Error?) {
        guard let waiter = connectWaiter else { return }
        connectWaiter = nil
        targetID = nil
        if central.isScanning && !isScanning { central.stopScan() }
        if let error {
            if let p = peripheral { central.cancelPeripheralConnection(p) }
            writeCharacteristic = nil
            waiter.resume(throwing: error)
        } else {
            waiter.resume()
        }
    }

    private func write(_ data: Data) async throws {
        guard let p = peripheral, let c = writeCharacteristic else {
            throw LightError.connectionLost
        }
        guard c.properties.contains(.write) else {
            p.writeValue(data, for: c, type: .withoutResponse)
            return
        }
        writeCount += 1
        let attempt = writeCount
        try await withCheckedThrowingContinuation { (continuation: CheckedContinuation<Void, Error>) in
            writeWaiter = continuation
            p.writeValue(data, for: c, type: .withResponse)
            Task { @MainActor in
                try? await Task.sleep(nanoseconds: 4_000_000_000)
                if self.writeCount == attempt {
                    self.finishWrite(with: LightError.timedOut)
                }
            }
        }
    }

    private func finishWrite(with error: Error?) {
        guard let waiter = writeWaiter else { return }
        writeWaiter = nil
        if let error { waiter.resume(throwing: error) } else { waiter.resume() }
    }

    /// Lets go of the controller after 30 s so the BanlanX app can still use it.
    private func scheduleIdleDisconnect() {
        idleTask?.cancel()
        idleTask = Task { @MainActor in
            try? await Task.sleep(nanoseconds: 30_000_000_000)
            if !Task.isCancelled { self.disconnect() }
        }
    }

    fileprivate func handleDiscovery(_ p: CBPeripheral, name: String?, maker: Data?, rssi: Int) {
        if let target = targetID, connectWaiter != nil, p.identifier == target {
            if !isScanning { central.stopScan() }
            connect(p)
            return
        }
        guard isScanning else { return }

        let bytes = maker.map { [UInt8]($0) } ?? []
        // BanlanX manufacturer IDs 0x5053 ("SP") and 0x13BD, little-endian.
        let makerMatch = bytes.count >= 2
            && ((bytes[0] == 0x53 && bytes[1] == 0x50) || (bytes[0] == 0xBD && bytes[1] == 0x13))
        let nameMatch = name?.uppercased().hasPrefix("SP") ?? false
        let isBanlanX = makerMatch || nameMatch
        guard isBanlanX || name != nil else { return }

        let light = FoundLight(id: p.identifier, name: name ?? "Unnamed light controller",
                               looksLikeBanlanX: isBanlanX, signal: rssi)
        if let index = found.firstIndex(where: { $0.id == light.id }) {
            found[index] = light
        } else {
            found.append(light)
        }
        found.sort { a, b in
            if a.looksLikeBanlanX != b.looksLikeBanlanX { return a.looksLikeBanlanX }
            return a.signal > b.signal
        }
    }

    fileprivate func handleStateChange(_ state: CBManagerState) {
        switch state {
        case .poweredOn: finishStateWaiters(with: nil)
        case .poweredOff, .unsupported: finishStateWaiters(with: LightError.bluetoothOff)
        case .unauthorized: finishStateWaiters(with: LightError.bluetoothNotAllowed)
        default: break
        }
    }

    fileprivate func handleDisconnect() {
        writeCharacteristic = nil
        finishConnect(with: LightError.connectionLost)
        finishWrite(with: LightError.connectionLost)
    }

    fileprivate func handleServices(of p: CBPeripheral, error: Error?) {
        guard let service = p.services?.first(where: { $0.uuid == LightController.serviceUUID }) else {
            finishConnect(with: error ?? LightError.wrongDevice)
            return
        }
        p.discoverCharacteristics([LightController.writeUUID], for: service)
    }

    fileprivate func handleCharacteristics(of service: CBService, error: Error?) {
        guard let c = service.characteristics?.first(where: { $0.uuid == LightController.writeUUID }) else {
            finishConnect(with: error ?? LightError.wrongDevice)
            return
        }
        writeCharacteristic = c
        finishConnect(with: nil)
    }
}

// MARK: - CoreBluetooth callbacks (they arrive on the main queue)

extension LightController: CBCentralManagerDelegate, CBPeripheralDelegate {
    nonisolated func centralManagerDidUpdateState(_ central: CBCentralManager) {
        let state = central.state
        MainActor.assumeIsolated { handleStateChange(state) }
    }

    nonisolated func centralManager(_ central: CBCentralManager, didDiscover peripheral: CBPeripheral,
                                    advertisementData: [String: Any], rssi RSSI: NSNumber) {
        let localName = advertisementData[CBAdvertisementDataLocalNameKey] as? String
        let maker = advertisementData[CBAdvertisementDataManufacturerDataKey] as? Data
        let rssi = RSSI.intValue
        MainActor.assumeIsolated {
            handleDiscovery(peripheral, name: peripheral.name ?? localName, maker: maker, rssi: rssi)
        }
    }

    nonisolated func centralManager(_ central: CBCentralManager, didConnect peripheral: CBPeripheral) {
        MainActor.assumeIsolated {
            peripheral.discoverServices([LightController.serviceUUID])
        }
    }

    nonisolated func centralManager(_ central: CBCentralManager, didFailToConnect peripheral: CBPeripheral,
                                    error: Error?) {
        MainActor.assumeIsolated { finishConnect(with: error ?? LightError.connectionLost) }
    }

    nonisolated func centralManager(_ central: CBCentralManager, didDisconnectPeripheral peripheral: CBPeripheral,
                                    error: Error?) {
        MainActor.assumeIsolated { handleDisconnect() }
    }

    nonisolated func peripheral(_ peripheral: CBPeripheral, didDiscoverServices error: Error?) {
        MainActor.assumeIsolated { handleServices(of: peripheral, error: error) }
    }

    nonisolated func peripheral(_ peripheral: CBPeripheral, didDiscoverCharacteristicsFor service: CBService,
                                error: Error?) {
        MainActor.assumeIsolated { handleCharacteristics(of: service, error: error) }
    }

    nonisolated func peripheral(_ peripheral: CBPeripheral, didWriteValueFor characteristic: CBCharacteristic,
                                error: Error?) {
        MainActor.assumeIsolated { finishWrite(with: error) }
    }
}
```

---

## File B: `LightIntents.swift` (targets: LivingRoom + LightsWidgetExtension)

```swift
import AppIntents

enum LightColor: String, AppEnum, CaseIterable {
    case warmWhite, white, red, green, blue, purple

    static let typeDisplayRepresentation: TypeDisplayRepresentation = "Light Color"
    static let caseDisplayRepresentations: [LightColor: DisplayRepresentation] = [
        .warmWhite: "Warm White",
        .white: "White",
        .red: "Red",
        .green: "Green",
        .blue: "Blue",
        .purple: "Purple",
    ]

    var label: String {
        switch self {
        case .warmWhite: return "Warm"
        case .white: return "White"
        case .red: return "Red"
        case .green: return "Green"
        case .blue: return "Blue"
        case .purple: return "Purple"
        }
    }

    var rgb: (UInt8, UInt8, UInt8) {
        switch self {
        case .warmWhite: return (255, 140, 40)
        case .white: return (255, 255, 255)
        case .red: return (255, 0, 0)
        case .green: return (0, 255, 0)
        case .blue: return (0, 0, 255)
        case .purple: return (160, 0, 255)
        }
    }
}

// "LiveActivityIntent" makes iOS run these in the app (in the background),
// where Bluetooth is allowed, even when tapped on the widget.

struct LightsPowerIntent: LiveActivityIntent {
    static let title: LocalizedStringResource = "Turn Living Room Lights On or Off"

    @Parameter(title: "Turn On")
    var turnOn: Bool

    init() {}
    init(turnOn: Bool) { self.turnOn = turnOn }

    func perform() async throws -> some IntentResult {
        try await LightController.shared.setPower(turnOn)
        return .result()
    }
}

struct LightsBrightnessIntent: LiveActivityIntent {
    static let title: LocalizedStringResource = "Set Living Room Brightness"

    @Parameter(title: "Brightness (%)")
    var percent: Int

    init() {}
    init(percent: Int) { self.percent = percent }

    func perform() async throws -> some IntentResult {
        try await LightController.shared.setBrightness(percent)
        return .result()
    }
}

struct LightsColorIntent: LiveActivityIntent {
    static let title: LocalizedStringResource = "Set Living Room Color"

    @Parameter(title: "Color")
    var color: LightColor

    init() {}
    init(color: LightColor) { self.color = color }

    func perform() async throws -> some IntentResult {
        try await LightController.shared.setColor(color)
        return .result()
    }
}
```

---

## File C: `ContentView.swift` (target: LivingRoom)

```swift
import SwiftUI

struct ContentView: View {
    @ObservedObject private var lights = LightController.shared
    @State private var brightness: Double = 100
    @State private var showPicker = false

    var body: some View {
        NavigationStack {
            Group {
                if lights.savedName == nil || showPicker {
                    pickerView
                } else {
                    controlsView
                }
            }
            .navigationTitle("Living Room")
        }
        .onAppear { brightness = Double(lights.brightness) }
    }

    // MARK: Controls

    private var controlsView: some View {
        ScrollView {
            VStack(spacing: 24) {
                HStack(spacing: 16) {
                    bigButton("On", icon: "lightbulb.fill", tint: .orange) {
                        try await lights.setPower(true)
                    }
                    bigButton("Off", icon: "lightbulb.slash", tint: .gray) {
                        try await lights.setPower(false)
                    }
                }

                VStack(alignment: .leading, spacing: 8) {
                    Text("Brightness \(Int(brightness))%").font(.headline)
                    Slider(value: $brightness, in: 1...100, step: 1, onEditingChanged: { editing in
                        if !editing {
                            let value = Int(brightness)
                            run { try await lights.setBrightness(value) }
                        }
                    })
                    .tint(.orange)
                }

                VStack(alignment: .leading, spacing: 8) {
                    Text("Color").font(.headline)
                    LazyVGrid(columns: Array(repeating: GridItem(.flexible(), spacing: 12), count: 3), spacing: 12) {
                        ForEach(LightColor.allCases, id: \.self) { color in
                            Button {
                                run { try await lights.setColor(color) }
                            } label: {
                                Text(color.label)
                                    .font(.body.weight(.semibold))
                                    .frame(maxWidth: .infinity)
                                    .padding(.vertical, 14)
                                    .background(color.swatch.opacity(0.3), in: RoundedRectangle(cornerRadius: 12))
                            }
                            .buttonStyle(.plain)
                        }
                    }
                }

                if lights.isBusy {
                    ProgressView()
                }
                if !lights.message.isEmpty {
                    Text(lights.message)
                        .foregroundStyle(.red)
                        .multilineTextAlignment(.center)
                }

                VStack(spacing: 6) {
                    Text("Controller: \(lights.savedName ?? "")")
                        .font(.footnote)
                        .foregroundStyle(.secondary)
                    Button("Choose a different controller") { showPicker = true }
                        .font(.footnote)
                }
                .padding(.top, 8)
            }
            .padding()
        }
    }

    private func bigButton(_ title: String, icon: String, tint: Color,
                           action: @escaping () async throws -> Void) -> some View {
        Button {
            run(action)
        } label: {
            VStack(spacing: 8) {
                Image(systemName: icon).font(.system(size: 34))
                Text(title).font(.title3.bold())
            }
            .frame(maxWidth: .infinity)
            .padding(.vertical, 28)
        }
        .buttonStyle(.borderedProminent)
        .tint(tint)
    }

    private func run(_ action: @escaping () async throws -> Void) {
        // Errors are shown through lights.message.
        Task { try? await action() }
    }

    // MARK: Picker

    private var pickerView: some View {
        List {
            Section {
                Text("Close the BanlanX app first (swipe it away). The controller only talks to one app at a time.")
                    .font(.callout)
            }

            Section(lights.isScanning ? "Searching…" : "Found") {
                if lights.found.isEmpty && !lights.isScanning {
                    Text("Nothing found. Is the controller powered on?")
                        .foregroundStyle(.secondary)
                }
                ForEach(lights.found) { light in
                    Button {
                        lights.choose(light)
                        showPicker = false
                    } label: {
                        HStack {
                            VStack(alignment: .leading, spacing: 2) {
                                Text(light.name)
                                if light.looksLikeBanlanX {
                                    Text("Looks like your controller")
                                        .font(.caption)
                                        .foregroundStyle(.green)
                                }
                            }
                            Spacer()
                            Image(systemName: "chevron.right").foregroundStyle(.tertiary)
                        }
                    }
                    .foregroundStyle(.primary)
                }
            }

            Section {
                Button(lights.isScanning ? "Searching…" : "Search again") {
                    Task { await lights.startScan() }
                }
                .disabled(lights.isScanning)

                if lights.savedName != nil {
                    Button("Cancel") {
                        lights.stopScan()
                        showPicker = false
                    }
                }
            }

            if !lights.message.isEmpty {
                Section { Text(lights.message).foregroundStyle(.red) }
            }
        }
        .task { await lights.startScan() }
    }
}

extension LightColor {
    var swatch: Color {
        switch self {
        case .warmWhite: return .orange
        case .white: return .gray
        case .red: return .red
        case .green: return .green
        case .blue: return .blue
        case .purple: return .purple
        }
    }
}

#Preview {
    ContentView()
}
```

---

## File D: `LightShortcuts.swift` (target: LivingRoom only)

```swift
import AppIntents

/// Siri and Shortcuts: "Turn on Living Room" / "Turn off Living Room".
struct LightShortcuts: AppShortcutsProvider {
    static var appShortcuts: [AppShortcut] {
        AppShortcut(
            intent: LightsPowerIntent(turnOn: true),
            phrases: ["Turn on \(.applicationName)", "\(.applicationName) lights on"],
            shortTitle: "Lights On",
            systemImageName: "lightbulb.fill"
        )
        AppShortcut(
            intent: LightsPowerIntent(turnOn: false),
            phrases: ["Turn off \(.applicationName)", "\(.applicationName) lights off"],
            shortTitle: "Lights Off",
            systemImageName: "lightbulb.slash"
        )
    }
}
```

---

## File E: `LivingRoomApp.swift` (target: LivingRoom)

```swift
import SwiftUI

@main
struct LivingRoomApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```

---

## File F: `LightsWidget.swift` (target: LightsWidgetExtension)

```swift
import AppIntents
import SwiftUI
import WidgetKit

struct LightsEntry: TimelineEntry {
    let date: Date
}

struct LightsProvider: TimelineProvider {
    func placeholder(in context: Context) -> LightsEntry {
        LightsEntry(date: .now)
    }

    func getSnapshot(in context: Context, completion: @escaping (LightsEntry) -> Void) {
        completion(LightsEntry(date: .now))
    }

    func getTimeline(in context: Context, completion: @escaping (Timeline<LightsEntry>) -> Void) {
        completion(Timeline(entries: [LightsEntry(date: .now)], policy: .never))
    }
}

struct LightsWidgetView: View {
    @Environment(\.widgetFamily) private var family

    var body: some View {
        VStack(alignment: .leading, spacing: 10) {
            Label("Living Room", systemImage: "sofa.fill")
                .font(.headline)
                .lineLimit(1)

            HStack(spacing: 10) {
                Button(intent: LightsPowerIntent(turnOn: true)) {
                    tile("On", icon: "lightbulb.fill")
                }
                .tint(.orange)

                Button(intent: LightsPowerIntent(turnOn: false)) {
                    tile("Off", icon: "lightbulb.slash")
                }
                .tint(.gray)
            }

            if family == .systemMedium {
                HStack(spacing: 10) {
                    Button(intent: LightsBrightnessIntent(percent: 25)) {
                        small("Dim")
                    }
                    Button(intent: LightsBrightnessIntent(percent: 100)) {
                        small("Bright")
                    }
                    Button(intent: LightsColorIntent(color: .warmWhite)) {
                        small("Warm")
                    }
                }
                .tint(.orange)
            }
        }
        .buttonStyle(.bordered)
        .containerBackground(.fill.tertiary, for: .widget)
    }

    private func tile(_ title: String, icon: String) -> some View {
        VStack(spacing: 4) {
            Image(systemName: icon).font(.title2)
            Text(title).font(.subheadline.bold())
        }
        .frame(maxWidth: .infinity, maxHeight: .infinity)
    }

    private func small(_ title: String) -> some View {
        Text(title)
            .font(.footnote.bold())
            .frame(maxWidth: .infinity)
    }
}

struct LightsWidget: Widget {
    let kind = "LightsWidget"

    var body: some WidgetConfiguration {
        StaticConfiguration(kind: kind, provider: LightsProvider()) { _ in
            LightsWidgetView()
        }
        .configurationDisplayName("Living Room Lights")
        .description("Turn the living room lights on and off.")
        .supportedFamilies([.systemSmall, .systemMedium])
    }
}
```

---

## File G: `LightsWidgetBundle.swift` (target: LightsWidgetExtension)

```swift
import SwiftUI
import WidgetKit

@main
struct LightsWidgetBundle: WidgetBundle {
    var body: some Widget {
        LightsWidget()
    }
}
```
