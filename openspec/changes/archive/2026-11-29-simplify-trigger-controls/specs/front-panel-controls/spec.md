## REMOVED Requirements

### Requirement: Each Trigger Has a Selector/Fire Button, Volume Encoder, and Yellow Activity LED
**Reason**: Modeled two separate encoders per trigger (a push-encoder for sample browsing/assigning, doubling as a fire button when closed, plus a separate plain volume encoder). The actual hardware has only one encoder per trigger, plus a separate dedicated fire button — simpler, and it removes the overloaded press semantics this requirement had.
**Migration**: Replaced by "Each Trigger Has a Fire Button and Yellow Activity LED" and "Each Trigger's Encoder Is Mode-Dependent" below.

The device SHALL provide 4 trigger control groups (T1-T4), each with: a yellow activity LED, a push-encoder ("trigger selector") that browses and assigns an onboard sample while that trigger's Sample Picker is open and otherwise fires/auditions that trigger's currently assigned sample when pressed, and a rotary encoder that continuously controls that trigger's output volume.

#### Scenario: Trigger activity LED
- **WHEN** trigger T<n> is triggered, whether via its rear-panel trigger input or its front-panel selector fire action
- **THEN** T<n>'s yellow activity LED lights momentarily

#### Scenario: Firing a trigger for audition
- **WHEN** the user presses trigger T<n>'s selector while T<n>'s Sample Picker is not open
- **THEN** the device plays T<n>'s currently assigned sample immediately at T<n>'s full VOL setting (a button press carries no intensity/velocity, unlike a rear-panel trigger pulse), useful for deciding which sample to use

#### Scenario: Adjusting a trigger's volume
- **WHEN** the user turns trigger T<n>'s volume encoder
- **THEN** T<n>'s output volume changes immediately, and the new value is reflected as T<n> VOL on Edit mode Page 2 if that page is displayed

## ADDED Requirements

### Requirement: Each Trigger Has a Fire Button and Yellow Activity LED
The device SHALL provide 4 trigger control groups (T1-T4), each with a yellow activity LED and a momentary fire button. The fire button SHALL always play a sample for audition: the trigger's currently *assigned* sample when its Sample Picker is not open, or the currently *highlighted* (not-yet-assigned) candidate sample when its Sample Picker is open — letting the user preview a candidate before committing to it.

#### Scenario: Trigger activity LED
- **WHEN** trigger T<n> is triggered, whether via its rear-panel trigger input or its front-panel fire button
- **THEN** T<n>'s yellow activity LED lights momentarily

#### Scenario: Firing the assigned sample for audition
- **WHEN** the user presses trigger T<n>'s fire button while T<n>'s Sample Picker is not open
- **THEN** the device plays T<n>'s currently assigned sample immediately at T<n>'s full VOL setting (a button press carries no intensity/velocity, unlike a rear-panel trigger pulse)

#### Scenario: Previewing a candidate while browsing
- **WHEN** the user presses trigger T<n>'s fire button while T<n>'s Sample Picker is open
- **THEN** the device plays the currently highlighted (not-yet-assigned) sample immediately, without changing T<n>'s assignment

### Requirement: Each Trigger's Encoder Is Mode-Dependent
The device SHALL provide one push-encoder per trigger (T1-T4) whose behavior depends on the current mode/page: in Play mode or while Edit mode Page 2 is displayed, turning it adjusts that trigger's output volume (`T<n> VOL`); while Edit mode Page 1 is displayed, turning it browses that trigger's onboard sample list (opening the Sample Picker, see `edit-mode-ui`) and pressing it assigns the highlighted sample.

#### Scenario: Encoder adjusts volume in Play mode
- **WHEN** the user turns trigger T<n>'s encoder while the device is in Play mode
- **THEN** T<n>'s output volume changes immediately

#### Scenario: Encoder adjusts volume on Edit mode Page 2
- **WHEN** the user turns trigger T<n>'s encoder while Edit mode Page 2 is displayed
- **THEN** T<n>'s output volume changes immediately, and the new value is reflected as T<n> VOL

#### Scenario: Encoder browses samples on Edit mode Page 1
- **WHEN** the user turns trigger T<n>'s encoder while Edit mode Page 1 is displayed
- **THEN** the device opens and scrolls T<n>'s Sample Picker (see `edit-mode-ui`)
