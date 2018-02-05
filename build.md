# design
## functional requirement
What is the intended purpose of the computer system?

| function | example | comment
| -------- | ------- | -------
| high CPU | server, workstation
| many threads | application, games
| high I/O | server
| high GPU | games, workstation

## component selection
What to considering when selecting the computer components?
* The [functional requirement](#functional-requirement) should determine which component or components are the main features and subsequently expands or restricts the choice of other components.

| component | influences or is influenced by
| --------- | ------------------------------
| [case](case) | [cooler system](cooler), [GPU](gpu), [motherboard](motherboard), [memory](memory)
| [cooler system](cooler) | [case](case), [CPU](cpu)
| [motherboard](motherboard) | [case](case), [cooler system](cooler), [CPU](cpu), [GPU](gpu), [memory](memory)
| [CPU](cpu) | [cooler system](cooler), [GPU](gpu), [motherboard](motherboard), [memory](memory)

## component effect
What effects to consider from the components?

| component | effect | control
| --------- | ------ | -------
| [CPU](cpu) | TDP | [cooler system](cooler), [case](case)

# note
| item | property | comment
| ---- | -------- | -------
| anti-static bags | conductive on the outside | Careful handling anti-static bags anti-static bags around electronic components.

# troubleshooting
| event | error | cause | consequence | remedy
| ----- | ----- | ----- | ----------- | ------
| powering up the computer | the fan spins for a second then the computer shuts down | unknown | computer does not power up |1. Try a different fan.<br/>2. Remove all memory and restart.<br/>2.1. Re-insert a memory and restart. Repeat until all memory are tested.<br/>3. Try a different CPU.

