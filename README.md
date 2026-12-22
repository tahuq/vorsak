# vorsak

Clock page CLK2612222055C, published 2026-12-22 20:55 UTC.

vorsak is a checker for the handwritten maintenance cards that mechanics attach to vintage bicycles in repair shops. It reads the card, compares each recorded service against a schedule for that frame and drivetrain, and prints the jobs that are overdue. Shops use it to decide what to tell a customer before the bike goes back on the floor.

## Why cards still matter

Many small shops keep paper cards clipped to the top tube of each bike. The card records the last brake pad change, the chain wear reading, the date the headset was repacked, and a few notes about odd quirks. Cards are fast to write and easy to read at a glance, but they are hard to compare across hundreds of bikes. vorsak takes the card's contents, typed in once, and does the comparison for the shop.

## Card format

Each card is a short text block. The first line gives the owner's last name and the frame serial. Following lines hold service entries in the form of a date, a short job name, and an optional reading. For example, a chain wear entry records the measured elongation in tenths of a percent. The job names are fixed, so the tool can match them to the schedule. Free text goes after a double dash and is never parsed.

## Schedules

The schedules folder holds one file per drivetrain family. A schedule lists each job, the interval in months or miles, and the reading at which the part should be replaced. Shops can add their own schedules for unusual builds. The default set covers derailleur systems, internal hub systems, and single speed conversions.

## Running a check

Run vorsak check with the path to the card. The output lists every job with its last date, the time since then, and a status word: current, due soon, or overdue. Jobs that have never been recorded are listed separately so the mechanic can decide whether to add a baseline entry.

The command also prints a short estimate of how many minutes each overdue job usually takes, based on the shop's own history. This lets the front desk quote a rough total without calling the bench.

## Sharing results

The report can be pasted into a message or printed for the customer. It deliberately avoids jargon. A line about brake pads reads like a plain sentence, and a line about the headset says that the bearings are rough and need attention before the next long ride.

## Limits

vorsak cannot inspect a bike. It does not know whether a cable is fraying or whether a wheel is out of true. It only reports what was written on the card, so a card that was not updated after a visit will make the bike look healthier than it is. Mechanics should treat the report as a reminder, not a diagnosis.

The tool also does not handle electric assist systems, which have their own service logs in the manufacturer's software. Those bikes need a separate process.

## Batch mode

When a shop has a rack of cards to review before a weekend rush, the batch command reads every card in a folder and writes one summary table. The table sorts bikes by the number of overdue jobs, so the most neglected machines rise to the top of the list.

## Adding a schedule

To write a new schedule, copy the closest existing file and rename it. Change the job names only if the new family uses different parts. Every interval must be a whole number. The validate command checks the file for missing fields and warns about intervals that look unusually short or long.

## Testing

The test folder contains a set of sample cards with known outcomes. Each card covers one edge case, such as a service entry with no reading or a date written in the wrong order. Add a sample whenever a shop reports a surprising result, and keep the expected output next to it.
