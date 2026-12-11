# iOS example: keyless car unlock

Here is a iOS project in Swift that handles this case. Unlocks a shared car for the person who booked it.

Driver scans at the car, the unlock service gets a yes or no, and the booking is logged.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## How to run it

1. Make a new iOS app in Xcode and copy the Swift files in.
2. Add `facerecognitionsdk.framework` to the target as Embed & Sign.
3. Fill in the license in `Check.swift` and run on an iPhone.

## Files

- `Check.swift`

## Things to know

The engine calls are slow enough that they should never run on the main queue.

The engine docs are in the linked SDK repo. Start there if the output looks odd.
