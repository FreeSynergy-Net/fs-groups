# fs-groups – Design

Pattern: Strangler Fig – the data package and the module `group` take over function by function; the old code stays reachable
in the Git history (commit `fe2fffe7911ff1ec55a11ff4546ce1945813b545`). Deviation: the old trunk is deleted at once instead of running in parallel.

fs-groups is a program without code: a program file (`program.toml`, fsp/1) plus ONE forms description (`forms/groups.toml`, a `manager`-shaped frontend, not a fill:
a fill cannot insert a third source and pane yet). The types Group and Membership belong to the module `group` (fs-module-group); frontends only show them.
A member is a REFERENCE (`who`) to a person of the module `person`; its name is asked of that module and nothing of a person is kept here (one person is one record).

Stable and bound: group create, change, delete, restore; member add, change role, remove, list. Not stable and therefore locked
(the command is named, no module serves it, the line says "not finished yet"): sub-group, move under a group, find groups, invite, open person.
Parameters that will change in the module and are therefore kept easy to change: the member reference (`who`, becomes a Person reference), role, kind and state (become choices).
