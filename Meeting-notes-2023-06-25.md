Participants:

 - @dhebbeker
 - @FiveTeethless
 - @ggarbereder

# system context

 - user
 - external data sink / external database
 - persistent background memory

# Layer "0"

Entities:

 - task
 - activity
 - scope

# Features excluded for MVP

 - scope-id
 - activities
 - id in generall
 - synchronization other than 1:1

# use-cases for MVP

For each host-system:

1. User wants to record the time used for a task. Only the accumulated time is recorded, not every timestamp.
2. User wants to list the times for each task (as a list).
3. User wants to create tasks with unique names.
4. User wants to delete tasks.
5. User wants to export the recorded task data which is stored by the system. This includes:
   - version number of the export format
   - name of each task
   - accumulated time in seconds for each task
   - using a text-based format like JSON, XML (see rapidXML), CSV (to be determined)
   - using UTF-8 encoding and `\n` line endings
   - export mechanism shall focus on serial interface (COM/UART)

Added to the [requirements](https://github.com/Task-Tracker-Systems/.github/wiki/Requirements).

# Other notes

 - Prototype fabrication (PCBA) by third-party (for example [JLCPCB](https://jlcpcb.com/) or [PCBWAVE](https://www.pcbwave.com/)) is simplified if hardware components are selected which are available with that third-party.

# Next meeting

 - regular meetings all 4 weeks beginning 2023-07-04 19:00-21:00 (Berlin time)