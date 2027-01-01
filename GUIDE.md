# Delinio Projector 1.16: user guide

A Windows desktop app for running many projects at once. One portfolio
file holds every project; each project is a list of tasks, groups,
milestones and gates, scheduled automatically from lengths in working
days, dependencies, typed dates, what an item waits on, and the working
calendar, and drawn as a Gantt chart or a calendar beside its table.
Around it: a portfolio view, a Tasks tab with a list and a board,
people, a history with undo, and export to PDF and Excel.

It tracks dates. It gives no advice on any deal, and nothing in it is
legal, tax, investment or brokerage advice.

Everything in the sample is invented and says so.

Installing, uninstalling and what the installer writes are in README.md, beside this file.

Menu paths are written with commas: File, Save is the Save entry of the File menu.

## Contents

- The first ten minutes
- The five tabs
- Impediments: what an item waits on
- The item's page
- Picking a date
- Timeline and calendar
- The Tasks tab
- How the schedule is computed
- Due dates and flags
- Templates
- Files and safety
- People and roles
- Export notes
- Known limits

## The first ten minutes

A new portfolio opens with one template in it, named "SAMPLE template
(invented; replace with your own stages)": four stages (Look, Offer,
Checks, Close), the first three ending at a go or no-go gate. It is a
stand-in. Your own stages go in its place; see Templates below.

**Start a project from a template**

1. Project, New Project... (Ctrl+Shift+N); or right-click in the
   Portfolio view, New Project....
2. Type a name and a start date. Dates are read as `2027-01-15`,
   `1/15/2027`, or `Jan 15, 2027`; `today` works. Or pick the day with
   the button beside the box; see Picking a date below.
3. Under "Start from", pick the template. The box opens on "Nothing
   (an empty project)"; left there, the project starts with no items.
4. OK. The project opens on the Project tab with its stages, items,
   lengths, dependencies and owners copied in, and its dates computed
   from the start you gave.

**Work the plan**

- Type in the table. Enter or F2 edits a cell; Enter keeps it, Esc
  drops it. Insert adds a task; Shift+Insert adds a milestone. With an
  open group as the current row the new row goes inside it, at its
  end; otherwise it goes right after the current row. A new group
  never goes inside the current group: it follows it, at its level.
- A new row is picked and its name is not opened, so the next Insert
  makes the next row. Type on the row, press F2 or double-click its
  name to name it.
- Days is the length in working days. A length of 0 is a milestone.
- Depends on takes row numbers: `3` (after row 3 finishes), `4SS`
  (starts with row 4), `5FS+2` (two working days after row 5 finishes),
  `6FF-1` (finishes a day before row 6 finishes). Separate several with
  commas. Ctrl+L links the selected rows in order. Groups picked along
  with tasks are left out of the link; pick groups only to link
  groups. The item's page offers the same as dropdowns.
- Start is the day the item starts. Type or pick it and the item
  starts that day, sooner or later than it stood, before the
  project's own start or long past; what it waits on gives way. An
  item still moves later when what it depends on runs late. See A
  date you set lands, under How the schedule is computed.
- Due is a date the schedule never moves. See Due dates below.
- Finish is the task's last working day. Type or pick it and the
  task's Days follow: the working days from its start to that day. A
  day that is not worked is taken as the working day before it. A
  day before the task's start moves the task whole: it keeps its
  working days and ends on that day. A milestone given a finish in
  the table moves to that day. A group takes no finish, and the app
  says why.
- Every Start, Finish and Due cell carries a small calendar at its
  right edge. Click it, or press F4 on the selected cell, to pick the
  day from a month; the day is written to the cell as if typed.
- The sign at the left of a name tells what the row is and how it
  fares; see The signs in the table below.
- Done takes a figure from 0 to 100. Typing 100 puts the item in
  review: finished, and waiting for a look. Typing the word done calls
  it done.
- Ctrl+I, or Enter on a row, opens the item's page. See The item's page
  below.
- Ctrl+D marks the selected rows done, in review or not. Alt+Up and
  Alt+Down move the selected rows.
- Ctrl+G groups the selected rows and Ctrl+U ungroups them. See Group
  and Ungroup below.
- Ctrl+Z undoes; Ctrl+Shift+Z or Ctrl+Y redoes. The History tab lists
  every step; double-click a step, or select it and press Go to Step,
  to return to it. The step the portfolio already stands at does
  nothing.
- Right-click the table's header to show or hide columns. Requires
  and Var. start hidden.

**Lists and sliders in the table**

- An Owner, a Depends on and a Waiting on cell carries a caret at its
  right end. Click the caret, or press F4 on the selected cell, for
  the list the item's page offers for that field. A click on the rest
  of the cell picks the row; a double click or F2 types in it. A pick
  from a list is one undo step.
- Owner: No owner, then the people, then New..., which opens the
  person form and puts the new person down as the owner. The present
  owner is ticked.
- Depends on: the project's other rows, ticked where the row depends
  on one now. Pick a row and this one waits for it to finish; pick a
  ticked row and the dependency is taken off. New task... and New
  milestone... ask a name, make the row just ahead of this one, and
  make this one depend on it. How it waits (start to start and the
  rest) and a lag are typed in the cell or set on the item's page.
- Waiting on: the project's open impediments, ticked where the row
  waits on one. Pick one to wait on it; pick a ticked one to let the
  row go from it. New impediment... opens the Add Impediment form for
  the row. A group that holds rows has no such list: it waits through
  what is in it.
- A click on a Days or a Done cell opens a small slider under the
  cell, the one on the item's page. Drag its dot; the figure beside
  it follows, and the value is the item's when you let go, as one
  undo step. Done runs from 0 to 100, and 100 puts the item in
  review, as typing it does. Days runs from 1 to 60 working days, or
  as far as the task already has; a longer length is typed in the
  cell. A click on the cell again, a click elsewhere on the table, or
  Esc puts the slider away.
- Or press the middle button on a Days or a Done cell and drag left
  or right: the slider shows at once and follows the pointer, and the
  value is the item's when the button comes up. Esc while the button
  is down drops it.
- A milestone has no Days slider, and a group that holds rows has
  neither: its length and its progress are those of what it holds.
- A press on one of these cells that becomes a drag still moves the
  row, and opens nothing.

**Move a column**

In the project's table and in the Portfolio view, each column's title
has a grip of six dots at its left.

- Press on the grip and drag sideways. A bold line shows where the
  column will land, and words by the pointer say it ("Owner: before
  Days"). Let go, and the title and its cells move together. Esc lets
  go of the column where it was.
- Or right-click the title: Move Column Left and Move Column Right
  move it one place.
- Or by keyboard: Ctrl+Shift+Left and Ctrl+Shift+Right move the column
  the current cell is in.
- In the Portfolio view the Schedule strip stays at the right end.
- The order is kept on this machine, for each of the two tables, and
  written the moment it changes. The PDF and the workbook keep their
  own column order.
- A column's edge is still dragged to resize it.

**Drag rows**

Press on a row and move it. With several rows picked, they move
together and keep their order.

- A bold line shows where the rows will land, and the words by the
  pointer say it: "Into 'Offer', at the end", "Before 'Inspection'".
- Over a group, the group is lit and the rows go inside it, at its end.
- Between two rows of an open group, they land exactly there.
- Under a group's last row the place could be inside the group or
  after it: the pointer's own indent decides, and the line and the
  words follow it.
- A row dropped on a folded group goes to its end, and the group opens
  to show it.
- A group cannot go inside itself; the words say so and nothing moves.
- Esc lets go without moving anything. A drop is one undo step.
- A group that loses its last row to a drag stays a group.

**Group and Ungroup**

Task, Group (Ctrl+G) and Task, Ungroup (Ctrl+U). On the toolbar Group
stands left of Ungroup.

- Group wraps the picked rows in a new group, named "New group",
  where they stand. It works at any level: rows picked inside a group
  become a group inside that group.
- Rows picked under one parent go into one group, in their order, at
  the place of the first of them, even where they do not touch. Rows
  picked under different parents get a group under each. A row picked
  along with a group above it goes with that group.
- Ungroup takes the picked rows out of their group and puts them
  right below it, in their order. A picked row that is in no group is
  left where it is; when none of the rows picked is in a group, the
  app says so.
- A group that loses its last row to Ungroup stays a group.
- Each is one undo step.

**Right-click**

- On a row: Add Task, Add Group, Add Milestone, Add Impediment..., then
  the row's own commands, with Delete last. A row that waits shows what
  it waits on, with Cleared: It Has Come, Edit Impediment..., and This
  Row No Longer Waits on It.
- In the empty space under the last row, or in an empty project: Add
  Task, Add Group, Add Milestone. Each is added at the end.
- Each entry that runs a command shows an icon: the toolbar's where
  the command has one there, and one drawn for the menu for Add
  Impediment..., Details... and Mark Done. The entries under what
  a row waits on show none.
- In a box you are typing in: Cut, Copy, Paste.
- In the Portfolio view, on a project's row: New Project..., then Open
  Project, Project Details... and the row's other commands. In the
  empty space under the rows, or in a portfolio with no project: New
  Project.... Every entry shows its icon.

**Save**

File, Save (Ctrl+S). The file is a `.pjtr` file wherever you choose to
keep it. Nothing is saved until you save; the app asks before closing
with unsaved changes.

While Save or Save As runs, a thin bar at the right end of the status
bar fills in four steps: the file made, read back, written to the
disk, and put in place of the one before. Full, it stays for a second
and goes. A save that fails takes it away at once, and the message
says why. Most saves are over before the bar can be watched filling;
what you will see is the full bar and its second. The recovery copy
the app keeps while you work is written without it.

**Export**

- File, Export PDF... (Ctrl+E). Choose the portfolio view with the
  Tasks list, the current project's chart with its table, or
  everything. Pages are US Letter, landscape, black and white.
- File, Export Excel... (Ctrl+Shift+E). One workbook with six sheets:
  Summary, Portfolio, Items, Impediments, People, Changes.

Every page and the workbook's Summary state the file they came from,
the app's version, and the time. If the portfolio had unsaved changes
when you exported, every page says so.

An export that is written says nothing on screen; the file is where
you chose to put it. Text too long for its cell in a PDF is cut
where it stands and written in full on a closing page. An export
that cannot be written says why. A workbook whose change record is
longer than a worksheet is written without its oldest lines, and
the notice line and the Summary sheet both say how many.

**See the sample**

Help, Open the Sample Portfolio shows four invented projects with every
flag in use. It is not saved anywhere unless you save it.

## The five tabs

| Tab | Key | What it shows |
|---|---|---|
| Portfolio | Ctrl+1 | One row per project: where it is, its status, the stage it is in, the next date to act by, its finish against its target, how much is done, and its reading. Above it, the load strip: how many open items fall in each week across every active project, a box for each week in red (#C1362F) in both themes. Beside it, each project's span on one time line. |
| Project | Ctrl+2 | One project: its table on the left; on the right its timeline, row for row, or its calendar. |
| Tasks | Ctrl+3 | The tasks and milestones of every active project. Board: a card for each, in five columns by status. List: every open one in order of the date to act by. Filter by how far ahead to look, by owner, and by project. |
| People | Ctrl+4 | Each person, their role, the part they play, and how many open items rest on them, how many of those are flagged, and how many items wait on them. |
| History | Ctrl+5 | Every step taken this session, to return to any of them, and the change record: who, when, what, from and to. |

## Impediments: what an item waits on

An impediment is something an item cannot be finished without: a signed
paper, an answer, a report. It has a name, and optionally the person it
rests on and the day it is expected.

- **Add one.** Right-click a row, Add Impediment...; or Task, Add
  Impediment...; or pick New impediment... under Waiting on in the
  item's page, or from the caret of the row's Waiting on cell. With
  several rows picked, all of them wait on the one. A name the project
  already has attaches that impediment instead of making a second.
  From whom lists the people and ends with New..., which opens the
  person form; the person is made with the impediment.
- **What it does to the schedule.** While it is open, an item that
  waits on it cannot finish before the day it is expected; with no day
  given, or once that day has passed, not before today. A day off moves
  to the next working day. Everything that depends on the item moves
  with it. An item that is done is not held.
- **On the chart.** The wait is drawn after the item's line as
  stripes of its own, yellow and leaning back, with a ring before the
  item and the words "waiting on" and the name beside it. The item
  carries the Hold flag.
- **Clear it.** When it has come: right-click a row that waits on it,
  then Cleared: It Has Come. It is cleared for every item at once and
  dated today; the items go back to their own dates. Ctrl+Z reopens it.
- **One impediment, several items.** Each item can also be let go on
  its own (This Row No Longer Waits on It) while the impediment stays
  open for the rest.
- **In the table.** The Waiting on column shows the open ones by name.
  The caret at the cell's right end lists them, to attach or let go.
  Typing a name there attaches it or makes it; several are parted by
  semicolons; emptying the cell lets the item go. A person's name typed
  there rests the impediment on that person.

## The item's page

Ctrl+I, Enter on a row, a double-click on a calendar bar, or
Details... on a card opens it. Everything on the page is saved together
on OK, as one undo step; Cancel changes nothing.

Each label has an icon beside it. What a field does is not written on
the page: point at its label or its box to read it. The mark at the
foot of the page says what the page saves.

- **Name, owner, dates, Requires, notes**, and whether a milestone is
  a go or no-go gate.
- **Working days, Calendar days, Finish.** A task's length, said three
  ways on one line. Type the working days and the other two follow.
  Type the calendar days, weekends and holidays counted, and the
  working days in them follow. Type or pick the finish and the days
  follow. OK saves the one touched last, as working days or as the
  finish. The finish shown is the last day of the work itself; where
  the item waits on an impediment, the line under In group says the
  day it is held to. A milestone given a finish becomes a task of that
  length. With Hard Stop ticked the line works back from the due date
  instead; see Hard Stop, below.
- **On weekends.** A tick, off unless you set it. A task with it is
  worked on Saturday and Sunday, or whichever days your week leaves
  out; a holiday is still a day off for it. Ticking or unticking it
  recounts the one of days and finish you did not touch last, and what
  the page shows is what OK saves. It is greyed for a milestone, which
  has no days of work; a group has none, and each task in it is set on
  its own.
- **Done.** A slider from 0 to 100 in whole percent, with the figure
  beside it. Drag it, or click along it. By keyboard: the arrows move
  it by 1, Page Up and Page Down by 10, Home and End go to 0 and 100.
  Reaching 100 ticks In review: the work is finished and waits for a
  look. A slider that only passes through 100 and comes back leaves
  the ticks as they were. A group has no slider; its progress is that
  of what it holds.
- **Under way.** Marks a task as started before any progress is
  entered.
- **In review.** Marks a task or a milestone as waiting for a look
  before it is called done; its card stands under Review on the board.
  Ticking it ticks Under way; unticking Under way unticks it. It moves
  no date. At 100 percent, untick it to call the item done.
- **Owner.** Pick a person, or type a name; a name typed that nobody
  has is added to People. New... at the end of the
  list opens the People panel's own form: name, organization, email,
  role, their part. The person is made when the page is saved, and only
  if the page still names them. Typing in the box never opens that
  form.
- **Start date, Due date.** Typed, or picked with the button beside
  the box. The start date is where the item starts: set sooner than
  what the item waits on allows, it is still taken, and what it waits
  on gives way; see A date you set lands. A start
  date on a weekend or a holiday stays on that day: it is the start
  shown, and the work is counted from the next day the task works.
  A date in the past is taken as given, before the project's own
  start too. The boxes take dates from 1990 to 2199.
- **Hard Stop.** A tick on the Due date line, for a task with a due
  date. Ticked, the task ends on its due date and is planned back
  from it by one of three: its working days, its calendar days or its
  start date. The one you set last is kept, and the page counts the
  other two from it as you type. The Finish shows where the work
  ends. Type or pick a finish and the Due date follows it, since such
  a task ends on its due date; of the Finish and the Due date, the
  one set last is the one kept. Unticked, the task runs forward from
  its start and
  the due date is a flag. It is greyed for a milestone. Nothing ticks
  it but a click on it, and it is never on to begin with. See A hard
  stop, under How the schedule is computed.
- **Repeats.** On the Due date line, for a task: Never, Daily, Weekly,
  Bi-Weekly, Monthly, Quarterly or Annually. A task that repeats is planned back
  from its due date whether Hard Stop is ticked or not. Picking a
  period does not tick Hard Stop, and the tick does not change
  Repeats. See A task that repeats, under How the schedule is
  computed.
- **Repeats, on a group's page.** One tick on the Due date line, with
  no period of its own. The line under it says what it brings round as
  the group stands. See A group that repeats its stack.
- **In group.** A dropdown of the project's groups and the top level.
  New group... at its end makes a group and puts the item in it.
- **Depends on.** One line per dependency: a dropdown of the project's
  other rows, how it waits (finish to start, start to start, finish to
  finish, start to finish), and a lag in working days. New task... and
  New milestone... at the end of the dropdown make the row this one
  will wait for; it is placed just ahead of this row.
- **Waiting on.** The item's impediments, picked from the project's
  open ones. New impediment... makes one, with whom it rests on and the
  day it is expected, typed or picked. The delete icon at the end of
  its line lets this item go and leaves the impediment for whatever
  else waits on it.
- **Picture.** The picture shown on the item's card. Choose Picture...
  takes a PNG, JPEG, BMP or GIF file; Use the Drawn One goes back to
  the picture drawn for its kind.

A thing made on the page and then removed from the page before OK is
never made.

## Picking a date

Every box that takes a date has a small calendar button beside it: on
the item's page (Finish, Start date, Due date, and Expected by on
its New Impediment form), New Project, Project Details, Duplicate
Project, both impediment forms, and the holiday's date in the Working
Calendar. A date can still be typed. In the project's table every Start,
Finish and Due cell has the same calendar at its right edge, and F4
opens the selected cell's month.

- The button opens a month under the box: on the month of the date in
  the box, or on this month when the box is empty or holds no date.
- **What the month marks.** A day off is shaded, with its figure in the
  quieter text. A holiday also wears a bracket over its figure, as on
  the timeline, and is named under the month.
  Today is underlined and bold. The day in the box is shown in reverse.
  No mark depends on color alone.
- **Pick** by clicking a day. The date is written into the box the way
  the app writes dates, and the month shuts. Nothing is saved until the
  form's own OK; in the Working Calendar, until its Add.
- **The arrows** at the top go to the previous and the next month.
  **Today** picks today.
- **By keyboard,** with the month open: the arrows move by a day and by
  a week, Page Up and Page Down by a month, Home and End to the month's
  first and last day; Enter picks the day; Esc shuts the month and
  changes nothing.
- A day off can be picked. The schedule already moves work off days
  that are not worked; a due date stays where you put it.

## Timeline and calendar

The Project tab shows the table with one of two views beside it. View,
Timeline and View, Calendar switch between them, as do the two icons
at the chart's top left: the line of dates with a marker for the
Timeline, the month sheet for the Calendar. The chosen one has a line
under it. The choice is remembered.

**Timeline.** The Gantt chart, row for row with the table.

- Weekends are shaded. A holiday is shaded the same and wears the
  group's bracket in the task's red, so the two read apart without
  color. The bracket stands in the axis, at the head of the lower row,
  over its own day, at every zoom that marks days: in from the day's
  two lines where the timeline names its days, and as wide as the day
  where it names weeks or more. Pointing at a holiday names it. Zoomed
  out past 3 units a day a day is too narrow to shade, and the legend
  says so; where a day is too narrow for the bracket's two ticks, its
  bar alone marks the day.
- The holidays shown are the ones that are on in the Working Calendar:
  your own, and each federal holiday whose tick is on.
- A task's bar is at half strength where it crosses a holiday: its
  line, its finished part, its stripes and its critical outline. The
  baseline's dashes are not dimmed.
- Every row has one ground. A band 4 units high, darker than the row,
  runs between rows, across the table and the timeline at one height.
- **Drag a task** by its middle to move it, by its right end to change
  its length, and by its left end to change its start. A start dragged
  later keeps the finish, so the task has fewer working days, and that
  day becomes its earliest start. A start dragged sooner keeps the
  finish too, so the task has more working days; where the task waits
  on another by finish to start, that one is shortened to end in time,
  its lag counted. It is shortened to one day and no further; a
  milestone, a group, a done task and a held task are not shortened at
  all. Where that is not enough the dependency takes an overlap, so
  the start still lands on the day; see A date you set lands. An
  earliest start later than the new day is moved back to it. The left
  end stops at the task's last day. The whole drag is one undo step.
  A bar dropped on a weekend or a holiday starts there, and so does a
  start dragged onto one; the work is counted from the next day the
  task works, and the words beside the pointer say so. A task that
  ends on its due date, by a hard stop or because it repeats, is
  carried whole by its middle and its due date goes with it; its
  right end moves its due date, and its left end its start. The words
  beside the pointer say which.
  A bar runs from the first day of its work to the last, across the
  weekends and holidays between.
- **The line under the timeline.** A scroll bar with a red grip at
  each end. Drag the thumb to move through the dates; drag a grip to
  zoom. The grip follows the pointer and today's line stays where it
  is on the screen, so the other end of the view moves. With today's
  line out of view, or right beside the grip you drag, the other end
  stays on its date instead. A longer bar is more days across, a
  shorter one fewer. The closest zoom is three days across the chart;
  the farthest is 0.35 units a day. At its right are Zoom Out and Zoom
  In, each a factor of 1.25, as Ctrl with minus and plus are: today's
  line stays where it is, and with the line out of view the zoom turns
  about the middle of the chart. Zoom to sets the timeline to a
  week, a month, a quarter or a year starting on today: today is the
  first day in the pane, its line at the left edge, and the span's
  last day ends at the right edge. A template has no today, so its
  span starts on the template's own start. The menu marks the span in
  use until the zoom is changed by hand. Ctrl with the wheel, over
  the timeline, zooms about the pointer.
- **How far it goes.** Back to January 1, 2000 and on to December
  31, 2100, by the thumb, the wheel with Shift, and the middle mouse
  button. Where the project's own dates lie outside those years, the
  timeline reaches them: three weeks ahead of its first day, 150 days
  past its last. The bar covers the project's dates and where the
  view stands, with a year or more past either edge of the view, and
  is made again each time the view moves or the thumb is let go, so
  the end of the bar is never the end of the dates.
- **The bar under the table** is the same bar without the grips: drag
  its thumb, or click the track beside it. It shows when the columns
  are wider than the table. Every table in the app has it.
- **The middle mouse button,** held and dragged over the timeline,
  moves it: left and right through the dates, up and down through the
  rows, a whole row at a time, the table with it.
- View, Weekends on the Timeline and View, Holidays on the Timeline
  leave those days out. A day left out takes no room: Friday sits next
  to Monday, and every bar is as wide as its working days. Each place
  where days are left out is marked by a doubled tick on the axis and a
  firmer line down the rows, and the legend says what is left out.
- "Weekend" here means the days of the week your working calendar does
  not work, whichever days those are.
- While a task of the project is worked on weekends, the weekends
  cannot be left out: the Weekends switch is held on and greyed, and
  its tooltip says why.

**The marks on the timeline.** The legend under the chart names them
too, in these words, left to right: task, done, late, critical,
recurrence, milestone, go/no-go, group, baseline, due date,
impediment, hold, start, today, holiday; then what the axis shows.
The holiday key is there at the zooms that shade days off. The
colors below are the Dark theme's. In the Light theme the
white becomes the dark ink, and the cyan and the yellow are darkened so
they stay readable on a light ground. Every meaning is also carried by
a shape or a pattern, so none is told by color alone.

| Mark | Meaning |
|---|---|
| A thin red line | A task, from its start to its finish. |
| A white capsule with a fine ring, over the start of the line | The part of the task that is finished. A finished task is the capsule from end to end. |
| A cyan bracket: a line with a short tick down at each end | A group, over the span of its items. |
| A solid red diamond | A milestone, on its own row. |
| An open diamond | A go or no-go. |
| A heavy blue outline with round ends round a task, from its start to its finish, a hair of the ground between it and the line: the blue of a group's bracket, #46C7EB in the Dark theme and #138DAF in the Light. Round a milestone, a blue edge standing off its diamond | Critical: the next step in a series of linked items. It is open, it is linked to another item, and everything it waits on is done. An item called done wears none. Inside the outline a finished part shows as its line, and the outline stands in for its ring. |
| A row of dashes under the mark, white and red by turns, at one height on every row | The baseline's dates, once Project, Set Baseline has been used. |
| A thin blue-gray line from the end of one item to the start of the next | A dependency. It has no arrowhead. |
| An open capsule with a thin edge in the task's red, further along the task's own row | An occurrence still to come, of a task that repeats or of an item in its stack: where it will stand when that due date comes round. It cannot be picked or dragged. |
| The task's own red line, with no capsule about it, further along the row | The occurrence in hand: the one after a due date that has gone by with the row not marked done. Red stripes where its own work should be over by today. It cannot be picked or dragged either; the row is still the occurrence to mark done. |
| A red flag on an occurrence | A due date in that occurrence, on its own day, a weekend day included: the repeating task's, and the own due date of an item or a group that comes round with it. Open while ahead; solid where it is near or that occurrence would miss it. |
| A blue-gray line between two occurrences, and a cyan bracket over them on the group's row | The dependency and the group, drawn again for each occurrence in which both ends come round. |
| Red stripes leaning forward, in place of the line | Late, or will miss its due date. |
| A yellow ring before the item, and yellow stripes leaning back after its line | Held: the item waits on an impediment, and the stripes are the wait. |
| A small solid arrowhead before the item | Ready to start. |
| A red flag: a pole through the row with a pennant at the top | A due date. The pennant is solid when the date is near or missed, and open while it is ahead. |
| A cyan line down the chart | Today. It wears the group's color, as the critical outline does. |

The table's Flag column says Critical on each item the timeline
outlines, and the Calendar outlines their bars too. A group's Flag
says Critical when an item inside it is outlined; the group itself
wears no outline.

**The signs in the table.** Each row of the project's table has a sign
at the left of its name. The colors are the timeline's own.

| Sign | Meaning |
|---|---|
| A dot | A group. |
| A ring | A task. The part covered in the finished color, from twelve o'clock clockwise, is the part done. |
| A ring cut in four, in the task's red | A late task: its finish has passed, or its due date is missed or will be. |
| The same cut ring in yellow | A held task: it waits on an impediment. Late and held differ by color only, so the Flag column says which in words. A task both late and held shows as late. |
| A solid diamond | A milestone. It keeps its red when late; the Flag column says so. |
| An open diamond | A go or no-go. |
| Any of these in the finished color: white in the Dark theme, near-black in the Light theme | The row is done. |
| A flag at the right of the name | The row has a due date and is not done. The pennant is open while the date is ahead, and solid when it is near or missed, as on the timeline. |

The PDF's table carries neither the signs nor the flag; its Flag
column says the same in words.

**Calendar.** Weeks as rows, Monday first, months marked, today
marked. Its colors are the timeline's.

- Each task is a bar across its days, a piece in every week it
  crosses. An end is round where the task starts and where it ends, as
  a bar of the timeline is, and square where the task runs on into
  another week. A critical task's bar is outlined in blue, a hair
  of the ground inside the outline. A milestone is a diamond on its
  day. A due date is a small pennant on its day.
- The occurrences still to come of a task that repeats, and of each
  item in its stack, are open boxes with the item's name, each over
  its own days. A click on one picks nothing. The occurrence in hand,
  after a due date that has gone by, is the item's own box, filled as
  a task's box is, or drawn late as a late task's box is where its
  work should be over. Each occurrence's due date has its pennant at
  the head of its day, and so has the own due date of an item that
  comes round with it. The Calendar draws no group line for an
  occurrence; the timeline does.
- An open group shows through its items. A group folded in the table
  shows as one bracket over its span.
- Weekends and holidays are shaded. A holiday wears the bracket at the
  head of its day and is named beside its figure. A task's bar is at
  half strength in a holiday's day. The calendar always shows every
  day, so the two toggles are greyed there, as is Zoom, and the line
  under the timeline is not shown.
- A click on a bar picks its row in the table; a double-click opens
  the item's page.
- **Drag a bar** and the item starts on the day you drop it on. It
  keeps its working days, so it is laid again across the weekends and
  holidays between. Whatever part of the bar you take hold of, its
  start goes to the day under the pointer when you let go.
- **Drag an edge.** The left edge of a task's first day moves its
  start alone, and the right edge of its last day its finish alone;
  the working days are counted again. The pointer turns to a
  two-headed arrow over an edge. A milestone and a folded group have
  no edges and are carried whole. The left edge stops at the task's
  last day.
- While a bar is held, the days it would cover are outlined and the
  words beside the pointer say what letting go will do. The wheel
  still moves the weeks, so a bar can be carried to a week that was
  out of sight. Let go on the day you took hold of, or off the days,
  and nothing changes. A drop is one undo step.
- These are the timeline's own edits, and its rules hold: see Drag a
  task, above, and A date you set lands.
- Go to Today (Ctrl+T) brings this week into view.
- The middle mouse button, held and dragged, moves the calendar up
  and down. Its seven days fill its width, so nothing moves sideways.
- It goes back to the week that holds January 1, 2000 and on to the
  week that holds December 31, 2100, by its scroll bar, the wheel
  and the middle button, and to the project's own dates where those
  lie outside. Its weeks are laid a year or more past what is in
  view and laid again as an end comes near, so its scroll bar goes a
  year or so at a time.
- Its legend says: task, done, critical, recurrence, late, hold,
  impediment, milestone, go/no-go, group, due date, today, holiday.

## The Tasks tab

Two icons at the left switch between the board and the list: the
one with a single slot is Board, the one with two is List, and the one
in use is underlined. The tab opens on the board; left on List, it
comes back on List.

**Board.** A card for every task and milestone of the active projects,
in five columns: To do, In progress, Hold, Review, Done. Each column's
head counts its cards. A new item starts under To do.

- **A card** shows its picture; under it one line, white for the part
  done and red for the rest; its title, its status as the first tag,
  then its flags; the project and row number; the owner; the date to
  act by and how far off it is; and, under Hold, what it waits on.
- **Move a card** by dragging it to another column: the column it is
  over is outlined, and Esc lets go. Or use the card's Move to...
  button, or right-click the card. Each move is one undo step.
  - To do: no progress, not started.
  - In progress: marked started.
  - Hold: the app asks what it waits on, and makes or attaches that
    impediment. Cancel leaves the card where it was.
  - Review: marked in review, and under way. No date moves, and its
    progress stays as it is.
  - Done: 100 percent, and no longer in review.
  - Leaving Hold clears what the card waited on. Any other task that
    was waiting on the same thing is let go with it.
  - Leaving Review clears the mark. A card at 100 percent moved from
    Review to In progress or To do goes back to 0 percent.
  - Reaching 100 percent, by the slider on the item's page or by 100
    typed in the table's Done cell, puts the card under Review. An
    item in review is not done: it has no Done flag, what depends on
    it is not Ready, and it stays in the list. A done card moved back
    to Review keeps its 100 percent and is open work again.
  - A card that is both held and in review stands under Hold until
    what it waits on has come; then it stands under Review.
  - Review is a place on the board and a tick on the item's page. It
    is not a flag: the table, the chart and the exports do not show it.
- **Pictures.** A card with no picture of its own shows a drawn one,
  with no word in it. A task's is a red bubble, #C1362F, with the
  task's number over it in white, in Arial Rounded MT Bold. A
  milestone's, and a go or no-go's, is a red diamond with a white one
  inside. The project's color does not tint it.
  Right-click, Choose Picture... puts one of your own on it; Use the
  Drawn Picture takes it off. A picture is fitted whole into 480 by 320
  and kept inside the portfolio file.
- **A task's number** is its place among the tasks of its project,
  counted from the top of the project's table: the first task is 1,
  the next 2, whatever groups they are in. Groups and milestones are
  not counted; a finished task and a task inside a folded group are.
  The number is drawn, not stored. Move a task up or down, or into a
  group, and it takes the number of its new place, and every task
  below it follows; add or delete a task and the ones below follow
  the same way. Undo puts the numbers back. This number is not the
  row number in the table's # column (1.1, 2.3), which counts groups
  and milestones too and is what the card's line under its title
  still shows.
- **Filters**, shared with the list: Look at (the next 7, 14, 30, 60 or
  90 days, or everything; what is already behind today always shows),
  Owned by, and In (one project).
- A column shows its first 30 cards; "Show 30 more" at its foot brings
  the next. The count at its head is always the whole count.
- Enter on a card, or a double-click, opens the item's page.

The tab opens on the view you used last.

## How the schedule is computed

The app schedules forward from the project's start, or from a start
date of the item's own, which may be earlier than the project's.

- **Working days.** The week ships Monday to Friday. Portfolio,
  Working Calendar... changes the week, ticks the federal holidays on
  and off, and adds holidays of your own. Two days from Monday March
  8, 2027 are March 8 to 9. Three more days after that are March 10 to
  12. Three more are March 15 to 17, over the weekend. The cases in
  this list are counted with only the holidays each one names.
- **Holidays.** Six working days from Monday March 15 end Monday March
  22. With Wednesday March 17 entered as a holiday they end Tuesday
  March 23.
- **Federal holidays.** New Year's Day, Martin Luther King Jr. Day,
  Washington's Birthday, Memorial Day, Juneteenth (from 2021),
  Independence Day, Labor Day, Columbus Day, Veterans Day,
  Thanksgiving Day and Christmas Day, each found by its rule in every
  year. One that falls on a Saturday is kept on the Friday before as
  well, and one on a Sunday on the Monday after. Two working days from
  Wednesday November 24, 2027 end Friday November 26 with Thanksgiving
  Day on, and Thursday November 25 with it off. Christmas Day 2027 is
  a Saturday, so Friday December 24 is a day off too. All eleven are
  on in a new portfolio. A day you
  had listed yourself keeps the name you gave it when the federal
  holiday on it is turned on, and taking yours off leaves the federal
  one. A holiday of your own is refused on a day that already holds
  one.
- **The Working Calendar page** has three parts: the days worked each
  week; Federal holidays, a tick for each of the eleven under one tick
  for all, each tick's tooltip giving its rule and its next date; and
  Your holidays, the list you keep, with a date and a name to add one.
  The status bar counts both: "holidays: 11 of 11 federal, 2 of your
  own".
- **On weekends.** A task ticked On weekends counts its days on every
  day of the week, holidays aside. Four working days from Thursday
  March 11, 2027 end Tuesday March 16; worked on weekends they end
  Sunday March 14. Each task is counted on its own calendar, and a lag
  is counted on the calendar of the item that waits.
- **Finish to start (FS).** B after A: B starts the working day after A
  ends. With a lag, `+2` adds two working days; `-1` is a lead and
  overlaps by one.
- **Start to start (SS), finish to finish (FF), start to finish (SF).**
  With A on January 11 to 13 and Thursday January 14 a holiday: a 2-day
  item `SS+1` on A runs January 12 to 13; a 2-day item FS after A runs
  January 15 to 18, over the holiday and the weekend; a 1-day item
  `FF+2` on that one lands on January 20.
- **Milestones.** A milestone after an item stands on the day that
  item's work ends, not the morning after. Work after the milestone
  starts the next working day.
- **Groups.** A group's dates are the span of what it holds. A group
  can be held by its start (FS or SS into it), not by its finish.
- **Impediments.** An open impediment holds the finish of each item
  that waits on it to the day it is expected, or to today when that is
  later or no day was given. A one-day task on Monday March 1, 2027
  that waits on something expected March 24 ends March 24, and the
  milestone after it moves with it.
- **Loops.** A dependency that would make an item wait on itself is
  refused, and the message names the loop.
- **The next step, and float.** An item is critical when it is the
  next step in a series of linked items: a task or a milestone that
  is not yet called done, that a dependency joins to at least one
  other item, and that waits on nothing still open. What it waits on
  is met as Ready counts it: an item it follows finish to start, or
  finish to finish, is done; an item it follows start to start, or
  start to finish, has begun. Work at 100 percent that waits in
  review is not yet called done, so it stays the marked step until
  it is. An item with no dependency to or from it is never critical.
  Where two chains run side by side, each has its own next step. The
  timeline and the Calendar outline the critical items, and the Flag
  column says so on each. Float is how many working days an item can
  slip before the project's finish moves. It does not decide the
  mark. The workbook gives it, and so do the timeline, when the
  pointer rests on an item, and the status line.
- **Baseline.** Project, Set Baseline keeps today's dates beside the
  live ones. The table's Var. column gives the drift in working days,
  and the row of dashes under each mark on the timeline stands on the
  baseline's dates.
- **A hard stop.** Set on a task's page, on the Due date line. It
  needs a due date, and it is for tasks. Without it a task runs
  forward from its start and its due date is a flag.
  - **Planned back from the due date.** The task ends on its due
    date and starts its working days before it, counting only the
    days it works. A 3-day task due Friday March 19, 2027 stands
    Wednesday to Friday. Give it 5 days and it starts Monday March
    15; give it 10 and it starts Monday March 8. The finish does not
    move. Move the due date to Friday March 26 and a 5-day task
    stands March 22 to 26. Where the due date falls on a day off, the
    work ends the last working day before it.
  - **By its start date.** A start date of Monday March 8 and a due
    date of Friday March 19 give the task the 10 working days from
    one to the other. A start date set after the due date moves the
    task whole: it starts that day, keeps its working days, and its
    due date goes with it. A tick on Hard Stop for a task whose start
    date is already after its due date is refused in words.
  - **By its calendar days.** The due date is the last of them. 7
    calendar days due Wednesday March 31 start Thursday March 25, and
    the task has the 5 working days in them. 60 calendar days due
    Wednesday June 16 start Sunday April 18: the start is shown as
    that Sunday, and the task has the working days from Monday April
    19 on, 42 with Memorial Day off.
  - **The one set last is kept.** Of working days, calendar days and
    start date, the task keeps the one set last and the other two are
    counted from it. The History says what was let go.
  - **Where the plan cannot be kept.** If the planned start would
    fall before something the task depends on allows, the task
    starts as early as it can, runs past its due date and is flagged
    Will miss. The due date itself never moves. The project's start
    does not hold a plan: twelve working days due Friday March 12,
    2027, in a project that starts Monday March 1, start Thursday
    February 25, ahead of the project. A due date already in the
    past is planned back from the same way: five days due Friday
    February 12 stand February 8 to 12.
  - **Moved by hand.** The task ends on its due date, so its finish
    set by hand is its due date moved: typing or picking its finish,
    and dragging its right end, move the due date, and what the task
    keeps is counted again. Dragging the bar whole carries the task
    and its due date together. Dragging its left end moves the start,
    through whichever of the three the task keeps.
  - **Off again.** Untick Hard Stop and the task runs forward again
    with the working days it had: from the start date it kept, if it
    kept one, and otherwise from the project's start or from what it
    waits on. Calendar days it kept are let go. A task that repeats
    is the exception: it goes on repeating, planned back from its
    due date as it was, with what it kept. Clearing the due date, or
    a length of 0 days, takes the hard stop off too.
  - **Only by hand.** Nothing in the app ticks Hard Stop but a click
    on the tick, and no new task has it.
- **A date you set lands.** A start, a finish or a due date is taken
  on the day you set it, wherever you set it: the table, a cell's
  calendar, the item's page, the timeline, the calendar. No date is
  refused for where its day falls. What gives way:
  - **A start sooner than what the task waits on allows.** A task it
    waits on by finish to start is cut short to end in time, down to
    one day. Where that is not enough, or the other is a milestone,
    a group, done, held, or ends on a due date of its own, the
    dependency takes an overlap: `3` becomes `3FS-2`. The task then
    starts on the day set, and still moves later when what it waits
    on runs later. The date a task already has, typed again into its
    Start cell, lands the same way: a task that what it waits on had
    pushed later comes back to that day. An overlap of more than
    2,000 working days is not kept: the dependency is removed, and
    the History says so.
  - **A dependency of the task's group.** Where the group is what
    waits, the overlap goes on the group's dependency, and the rest
    of the group may start sooner with it.
  - **A start date on a group above.** A task's own start date is
    where it starts, whatever start date a group above it has. A
    task with no start date of its own takes the latest start date
    of the groups above it. Setting a group's start date brings up
    to it the tasks in the group whose own start dates were sooner.
  - **A date that crosses the task's other end** moves the task
    whole, with its working days kept: a finish before its start, a
    start after the due date of a task that ends on its due date, a
    due date before the start date such a task keeps.
  - **A task that ends on its due date,** by a hard stop or because
    it repeats: its finish is its due date, so a finish set by hand
    moves the due date.
  - **Still refused, in words.** Text that is not a date; a day
    outside 1990 to 2199; a length over 5,000 working days; a finish
    on a group, and a group's start edge pulled on the timeline, a
    group's dates being those of what it holds; a start sooner than
    its plan for a task that comes before the repeating task in a
    group ticked to repeat; and a tick on Hard Stop or a period in
    Repeats for a task whose start date is after its due date.
  - **A milestone that waits on an open impediment** stands on the
    day it is held to, whatever start it is given, until the
    impediment is cleared.
- **A start date on a day off.** A start date on a weekend or a
  holiday stays on that day. A 2-day task given Saturday March 13,
  2027 starts that Saturday and finishes Tuesday March 16: its two
  days of work are the Monday and the Tuesday. The same holds for a
  milestone and for a group, and for a bar dropped or a start dragged
  onto such a day.
- **A start date before the project's start.** It is where the task
  starts. In a project that starts Monday March 1, 2027, a 5-day task
  given Monday February 8 stands February 8 to 12; given Monday June
  1, 2020 it stands June 1 to 5, 2020. A task linked after it starts
  the next working day after it ends. A task with no date and nothing
  before it starts on the project's start. The same holds
  for a milestone, for a group's start date and for a bar dragged or
  a start pulled there. The project's heading and the PDF's give the
  project's dates from its first item's start.
- **A task that repeats.** Set on the item's page, on the Due date
  line. It needs a due date, and it is for tasks: a milestone has
  none, and a group has a tick of its own, below.
  - **It is planned back.** A task that repeats ends on its due date
    and is planned back from it, with the Hard Stop tick on or off,
    so everything under A hard stop holds for it: it keeps its
    working days, its calendar days or its start date, the one set
    last.
  - **Marked done.** The same row moves to its next due date and
    stands at 0 percent, in one undo step; the History keeps a line,
    Next occurrence, with the due date that was finished and the one
    that follows. A baseline moves with it. A task at 100 percent
    that is in review is not done and has not moved on. An
    occurrence that was missed is not skipped: finishing a late one
    moves the row one period on, even if that day has passed too.
  - **One period on.** Daily: the next day the task works. Weekly:
    seven days on. Bi-Weekly: fourteen days on, every second week on
    the same day of the week. Monthly, Quarterly, Annually: the same day of the
    month, one, three or twelve months on; a task due the 31st is due
    the 28th or 29th in February and the 31st again in March.
    Working days and calendar days are counted back from each due
    date in turn. A start date the task keeps moves on by the same
    period as the due date: a start on the 13th is the 13th of the
    next month, whatever day of the week that is.
  - **What turns it off.** Never on the page; clearing the due
    date; or a length of 0 days. The Hard Stop tick is a switch of
    its own: taking it off does not stop the task repeating, and
    Never leaves the tick as it found it. Set to Never with no tick,
    the task runs forward again with the working days it had.
    A template keeps no dates, so nothing in it repeats. A duplicated
    project keeps its repeating tasks, each due as much later as the
    copy starts.
  - **What is drawn ahead.** The occurrences still to come stand on
    the task's row and on the Calendar as open outlines. The row
    itself holds one occurrence; the next exists when this one is
    done. The timeline and the Calendar reach as far as the next
    occurrence, so there is always one to see. The PDF draws the ones
    that fall inside the dates it covers and reaches no further for
    them. The Excel workbook and the table have no Repeats column.
  - **A flag on each.** Every occurrence has its due flag on its own
    due day. A date on a Saturday, a Sunday or a holiday keeps its
    day, and the occurrence's work ends the last working day before
    it; with On Weekends it ends on the day.
  - **When a due date has gone by.** With the row not marked done,
    the next occurrence is drawn as the task's own line; each one
    whose own due date has gone by too is drawn late, and the first
    still ahead is the plain line. Nothing is stored for it. Marking
    the row done moves the row one period on, never more, so a task
    three periods behind is marked done three times to catch up.
- **A group that repeats its stack.** Tick Repeats on a group's page.
  The group has no period of its own. In it, the tasks and milestones
  joined by dependencies to a task that repeats, through as many
  links as it takes, are that task's stack, as long as every one of
  them is inside the group. A group with nothing in it yet can be
  ticked first and filled after.
  - **Before and after.** What the repeating task waits on is planned
    back from its due date, link by link, as late as the dependencies
    allow; what waits on it follows it. With File, 1 day, due
    Wednesday March 31, 2027 and repeating monthly: Prepare, 2 days,
    ahead of it stands March 29 to 30; Gather, 3 days, ahead of that
    stands March 24 to 26; Confirm, after it, stands Thursday April 1.
  - **A hard stop ahead of the repeating task.** A task the stack
    plans back may have Hard Stop ticked on a due date of its own.
    Where that date is earlier than where the stack's plan would end
    it, the task ends on its own date, what it waits on is planned
    back from it in turn, and what stands between it and the
    repeating task is still planned back from the repeating task. In
    the case above, Prepare with a hard stop on Friday March 26
    stands March 25 to 26 and Gather March 22 to 24; File and
    Confirm do not move. A hard stop on the day the plan ends the
    task changes nothing. One that is later ends the task on its
    hard stop, and the repeating task, which waits on it, then reads
    will miss. Where what it waits on has no room ahead of the hard
    stop, the task reads will miss, as any hard stop does. The same
    holds for a task planned back from what follows the repeating
    task.
  - **A hard stop beside the repeating task.** A task of the stack
    may wait on something the stack plans back while nothing the
    stack plans waits on it. The stack does not plan such a task; it
    follows what it waits on. Where it has Hard Stop ticked, what it
    waits on is planned back from the hard stop when that is the
    earlier of the two, link by link, and the task ends on its own
    date. With Mail, one day, waiting on Gather in the case above,
    and a hard stop on Friday March 19, Mail stands on the 19th and
    Gather March 16 to 18; Prepare, File and Confirm do not move,
    and a week lies between Gather and Prepare. Only what the stack
    already plans back is moved, and only sooner: a task that ran
    from the project's start still does.
  - **What comes after a hard stop** acts as any task does. A task
    between a hard stop and the repeating task is planned back from
    the repeating task; any other follows what it waits on. A task
    with a hard stop of its own stands on its own date, so a second
    hard stop that waits on it, and is earlier than that allows,
    reads will miss. A hard stop on a task that follows the
    repeating task never moves the repeating task; where it is
    earlier than the repeating task allows, it reads will miss.
  - **Round together.** One of the stack marked done waits where it
    is. When the last of them is marked done, all of them return to 0
    percent and the due date moves one period on, in one undo step;
    the History keeps a line for each. In the case above File is
    then due Friday April 30, and the four stand April 23 to 27,
    April 28 to 29, April 30, and Monday May 3.
  - **A due date of its own.** A task or a milestone of the stack
    that has a due date of its own moves it on with the stack: seven
    days for a weekly stack and fourteen for a bi-weekly one; for a daily one, as many days as the
    repeating task's date moves; for a monthly, quarterly or annual
    one, the same day of the month one, three or twelve months on.
    The 29th, 30th or 31st is kept through a shorter month, and a
    date on a weekend or a holiday stays there. In the case above,
    Gather due March 31 is then due April 30 and, the time after,
    May 31; Confirm due Monday April 5 is due May 5 and then
    Saturday June 5. A group's own due date moves the same way when
    everything under it comes round; a group that also holds other
    work keeps its date. A task with Hard Stop ticked is planned
    back from its new date, and a start date it keeps moves on with
    it. The History has a line for each date moved, and the one undo
    puts them back. A due date typed by hand lets go of a day of the
    month kept for it. These dates go by the calendar while the work
    is planned in working days, so the two can part: an occurrence
    whose work would end after the item's own date shows that date's
    flag solid, as far ahead as the view is taken.
  - **Drawn ahead.** Each one's coming occurrences stand on its own
    row, and on the Calendar, as open outlines. On the timeline the
    links between them are drawn again in each occurrence, and the
    group's line, and the line of any group inside it, stands over
    each. Once the repeating task's due date has gone by, the whole
    next occurrence is drawn as the items' own lines. An item or a
    group with a due date of its own has its flag in each occurrence,
    at the end of that date.
  - **One task that repeats.** A stack has one. Where two tasks
    joined together both repeat they are no stack, and each repeats
    on its own; a repeating task joined to nothing repeats on its
    own. The line under the tick on the group's page says which.
  - **Where the plan cannot be kept.** A plan that would cost the
    repeating task its due date gives way: the due date is kept
    first, and what comes before it starts as early as it can.

**A typed date stays as typed.** Moving a project's start moves the
work that is scheduled from it. It does not move an earliest start or a
due date you typed on an item. That holds for a start
date the project's new start has passed as well: the task stays on its
date, ahead of the project.
Duplicate Project is different: a copy
started four weeks later carries its typed dates four weeks on.

## Due dates and flags

A due date is a promise the schedule cannot change. If the work feeding
it grows, the item's finish moves and the due date stays where it is.

One vocabulary is used in the table, the chart, the portfolio view, the
Tasks tab and both exports, worst first:

| Flag | Meaning |
|---|---|
| Past due | The due date has passed and the item is not done. |
| Will miss | The schedule finishes the item after its due date. |
| Late | The item's scheduled finish has passed and it is not done. |
| Due soon | The due date is within the second warning (3 days unless changed). |
| Due ahead | The due date is within the first warning (14 days unless changed). |
| Hold | The item waits on an open impediment. |
| Critical | The next step in a series of linked items: open, linked, and waiting on nothing still open. |
| Ready | Not started, and nothing holds it: it can be started today. |
| Done | Finished. |

The two warnings count calendar days to the due date. Portfolio,
Portfolio Settings... sets both, and the number of days after which an
untouched project reads Quiet.

A project's reading in the Portfolio view is every kind of trouble on
its open items, worst first, plus Quiet when nobody has edited it for
that many days. A project reads Clear only when no open item carries a
flag and its own target is not missed. A project can also carry a
target finish; the margin to it is shown in working days.

Closing or dropping a project asks for a reason, in words, and keeps it
with the date. A closed, dropped or on-hold project leaves the Tasks
tab and the load strip; it stays in the Portfolio view, which can show
or hide each status.

## Templates

A template is a project's skeleton: stages, items, lengths,
dependencies and owners, with no dates and no progress.

- Portfolio, New Template... starts an empty one.
- Project, Save as Template... keeps the current project's skeleton
  under a new name.
- To edit a template, pick it in the list at the top of the Project
  tab, where templates follow the projects as "Template: name". New
  Project offers every template under "Start from". The list ends
  with New..., which opens the New Project form; Cancel there leaves
  the project that was shown.

## Files and safety

- **One file.** A portfolio is one `.pjtr` file: readable JSON, with a
  format version. A file written by a newer format, a damaged file, or
  a file that breaks the model's rules is refused with the reason, and
  the desk is left as it was.
- **A file from Delinio Gantt.** Delinio Gantt is the name this app had
  before 1.14, and `.dgantt` was the extension of its files. Such a
  file opens as it is, from File, Open. It is never written: the
  first Save asks where to keep the portfolio as a `.pjtr` file,
  offering the same folder and the same name, and the `.dgantt` file
  is left exactly as it was. From then on Save writes the `.pjtr`
  file. Delinio Gantt does not open a `.pjtr` file. The app says
  nothing when such a file is opened or first saved; picking the
  `.dgantt` file itself in the Save dialog is refused, in words.
- **Backup.** The first save over an existing file in a session keeps
  the previous one beside it as `name.pjtr.bak`.
- **Recovery copy.** While you work, the app keeps a recovery copy of
  unsaved work in `%LOCALAPPDATA%\Delinio Projector`. If the app did not
  close cleanly, the next start offers it.
- **Settings.** Theme, hot keys, window size, zoom, column widths and
  order, the open tab, timeline or calendar, the two day toggles,
  board or list, and whether the toolbar is shown and where live in
  `%APPDATA%\Delinio Projector`, never in the portfolio file, so two
  people opening one file do not fight over a zoom level. A moved
  column writes the settings at once; the rest is written when the
  app is closed.
- **The toolbar's place.** Edit, Settings..., Toolbar: Top or Left,
  one at a time; with neither ticked it is hidden. View, Toolbar
  hides and shows it where it stood.
- **Hot keys.** Edit, Hot Keys... rebinds any command. The commands
  of the Task menu are listed under Task. A hot keys file kept by
  1.14 is brought forward when it is read: Alt+Right on Group and
  Alt+Left on Ungroup, the keys the two had, become Ctrl+G and
  Ctrl+U. A key you chose yourself for either is kept, and the old
  key stays where another of your commands already holds the new one.

## People and roles

Each person has a role: Owner, Admin (edits) or User (views). A
portfolio has exactly one Owner.

- A new portfolio starts with a placeholder person named "Owner". Add
  yourself with the role Owner, or give yourself the role, and the
  placeholder becomes you: there is no second person to remove.
- Later, giving the role to someone else hands it over: the former
  Owner becomes an Admin.

This build records the roles and every change with its author, and does
not enforce them: whoever opens the file can edit it. They are kept so
that sharing can be added without changing the file. Sharing outside
this machine today is by export: PDF or Excel.

## Export notes

- PDF pages are black and white on purpose: every meaning is carried by
  a shape or a pattern as well, so a page prints and copies cleanly.
  The chart on a page uses the timeline's marks: a gray line for a
  task, a black capsule for the finished part, black stripes for late.
- A project's chart pages are followed by a page of its impediments,
  the open ones first: what is waited on, from whom, the day expected,
  open or cleared, and the items that wait on it. A project with none
  has no such page.
- The PDF chart shows every day, weekends and holidays included,
  whatever the timeline on screen leaves out. There is no calendar page
  in the PDF.
- Where a task crosses a holiday, its line on a PDF page is a lighter
  gray. A page that names its days hangs the holiday's bracket over
  the day's name; most pages name weeks, and there the bracket hangs
  under the axis at the head of the day.
- The workbook's Summary sheet names the working week, the holidays
  you entered, and the federal holidays kept.
- Neither export says which tasks are worked on weekends.
- Text too long for its column is cut on the page and given in full on
  a closing page.
- Characters outside the Western European set print as `?` on a PDF
  page. The workbook carries them whole.
- The workbook's Items sheet carries each item's id, and its
  Impediments sheet carries the ids of the items each one holds; a PDF
  row carries the row number and name. To trace a figure on a PDF page
  to the file, use the workbook exported at the same time.
- The Summary sheet's totals are formulas over the other sheets' rows.
- Templates are not exported. Pictures are not exported.

## Known limits

- 64-bit Windows only. It is built and tested on Windows 11; no other
  version of Windows was tried.
- **The installer is not signed.** Windows SmartScreen may warn
  before it runs a copy that was downloaded. The installer's SHA-256
  is in `SHA256SUMS.txt`, beside this guide.
- **One copy at a time.** Nothing stops a second copy of the app
  from starting, and a double click on a portfolio file while the
  app is open starts one. The copies share one recovery copy and one
  settings file. If the first copy holds work not yet saved, the
  second can find its recovery copy and ask whether to restore it;
  that question is about the first copy's work. Save in the first
  copy before you open another file by a double click, or open the
  file there with File, Open. This is read in the app's code; two
  copies were not run together.
- **A double click after the app did not close cleanly.** The work
  that was not saved is offered first. Answer Yes and the app opens
  that work, not the file you clicked; open the file afterwards with
  File, Open. Answer No and the file you clicked opens.
- The table, the chart, the calendar and a card's picture are painted
  surfaces: a screen reader does not read their cells in this build.
  The table and the board are fully usable by keyboard; the calendar is
  worked with the mouse, and everything it shows is in the table.
- Rows are dragged with the mouse. By keyboard, Alt+Up and Alt+Down
  move them, and Ctrl+G and Ctrl+U group and ungroup them.
- The signs and the due flag are on the screen's table only. A late
  ring and a held ring differ by color alone; the Flag column says
  which.
- A grip holds today's line only while the line is in view and at
  least a hundredth of the view from the grip you drag. Nearer than
  that, or out of view, the other end stays on its date. When the
  other end reaches the timeline's first or last day it stops there,
  and the grip goes on following the pointer.
- **The ends of the dates.** The timeline and the Calendar stop at
  January 1, 2000 and December 31, 2100, unless the project's own
  dates lie outside those. The boxes take dates from 1990 to 2199;
  a plan that would begin before January 1, 1990 begins
  on that day.
- **The scroll bar goes a year or so at a time.** It ends a year or
  more past the view and is made again when let go, so reaching 2000
  by the thumb alone takes several drags unless the timeline is
  zoomed out. The Calendar's bar is the same. The wheel and the
  middle button go straight on. The thumb moves a little on the bar
  when it is let go after the view has been taken past the project's
  dates.
- **A span and yesterday.** With Week, Month, Quarter or Year picked,
  one unit of yesterday shows at the pane's left, so that today's
  line, two units wide, is seen whole.
- **Occurrences still to come** of a task that repeats are drawn as
  far forward as the view is taken.
- **A daily task's flags.** A task that repeats daily has a flag on
  every day it works; zoomed far out they stand shoulder to shoulder.
- **A hard stop of its own, drawn ahead.** A task of a stack with
  Hard Stop ticked is drawn in the occurrences still to come by
  carrying its place on as many working days as the repeating
  task's plan moves, with its flag on its own date; the row itself
  is planned back from that date when the occurrence comes round.
  Measured in three cases. After the repeating task (one day, a hard
  stop on the 9th, after a task repeating monthly from March 31,
  2027): May's outline stands on Tuesday the 11th with a solid flag
  on Sunday the 9th, and the row lands on Friday the 7th, two
  working days sooner. Ahead of it (two days, a hard stop on the
  26th): April's outline stands on April 26 to 27 with a solid flag
  on the 26th, and the row lands on April 23 to 26, one working day
  sooner; what it waits on is drawn one working day later than it
  lands, the same way. Beside it (one day, a hard stop on the 19th,
  waiting on a task the stack plans back): April's outline stands
  on April 20 with a solid flag on the 19th, and the row lands on
  the 19th, one working day sooner; what it waits on is drawn one
  working day later than it lands.
- **A hard stop that has no room.** A hard stop ahead of the
  repeating task or beside it still reads will miss where what it
  waits on cannot be done in time: where that would have to start
  before the project's start, or is itself a task with a hard stop
  of its own that ends it later. In the first what it waits on runs from the project's
  start; in the second it stands on its own date. In each the task
  stands where it stands with the group's tick off.
- **A start date of its own in a stack,** on a task with no hard
  stop, does not move on when the stack comes round.
- **A group that holds the stack and other work** keeps its own due
  date when the stack comes round.
- **A due date that would pass the year 2100** stays where it is
  when the stack comes round.
- **Bi-Weekly counts from the due date you give.** There is no
  separate choice of which of the two weeks; the due date says it.
  A due date typed for the other week moves every occurrence a week.
- **The occurrence in hand is drawn by dates alone.** It is the one
  after a due date earlier than today, whatever is marked done in a
  stack that is still waiting for its last item. It wears no percent,
  no critical outline and no hold stripes.
- **Two tasks that each repeat on their own** and are linked have
  their one line between the rows; it is not drawn again between
  their occurrences, which do not come round together.
- **A group that holds two tasks repeating on their own** has a line
  on its row over each one's occurrences; where those overlap, so do
  the lines.
- **In a group that repeats its stack,** a task with no date that
  comes ahead of the repeating task still starts on the project's
  start.
- **Ready** is not shown in a project whose own start is still
  ahead, even on a task whose own start date has come.
- **The Excel workbook's Portfolio sheet** gives each project's Start
  as the project's own start, not its first item's.
- In the Light theme the icons' ink stands 4.05 to 1 on the toolbar,
  3.66 under the pointer and 3.48 on a checked button. For the moment
  a button is held down it stands 2.87 to 1, under the 3 to 1 a mark
  is held to; the icon's white parts and its red still stand out.
- A span chosen in Zoom to is not kept across a restart; the zoom
  itself is.
- The Zoom Out and Zoom In icons under the timeline are not keyboard
  stops; Ctrl with minus and plus do the same. Zoom to is a stop.
- A bar is dimmed only over a holiday, not over a weekend, and only
  where a day is at least 3 units wide.
- A dimmed stretch stands under the contrast the rest of the chart
  keeps. The legend's key and the
  bracket over the day say the same in shape.
- On weekends is on the item's page only: the table has no column for
  it, and neither export says it. Pointing at the task's bar does.
- A right-click on the chart opens no menu.
- **Dragging on the calendar.** A bar is dragged with the mouse only.
  The calendar does not scroll by itself when a held bar reaches its
  top or its bottom; turn the wheel while you hold the bar. An
  occurrence still to come is not dragged, as it is not picked.
- **Nothing confirms an export.** After a PDF or a workbook is
  written, nothing on screen says so; the file is in the folder you
  chose. Only a failure speaks, and a workbook that could not hold
  the whole change record.
- **Nothing explains the first save of a `.dgantt` file.** Such a
  file opens with no remark, and its first Save opens the Save
  dialog on the same folder and name with `.pjtr`.
- **A file from 1.14 and a group's start date.** In 1.14 a start date
  on a group held every task in the group, a task with a sooner
  start date of its own included. A portfolio last saved by 1.14
  opens showing the dates 1.14 showed: each such task is given the
  group's date as its own start date. Nothing else in the file is
  changed, and the next save keeps it.
- **A list's tick is how things stood when it opened.** A pick closes
  the list, and the next opening shows the new state.
- **A list pick in Depends on is finish to start, with no lag.** Any
  other kind, and a lag, are typed in the cell or set on the item's
  page. A pick on a ticked row takes that dependency off whatever its
  kind or lag.
- **Days on the slider stops at 60,** or at the task's own length
  where that is more; a longer length is typed in the cell.
- **A group's Flag still says Critical** when an item inside it is
  the next step. The group wears no outline.
- **One blue for three marks.** The critical outline, a group's
  bracket and the today line wear the same blue.
- One calendar for the whole portfolio. A task can be set to work its
  weekends; nothing else about the calendar is per task or per project.
- The federal holidays are the eleven of the United States. No other
  country's are built in; add them as holidays of your own.
- A project has no owner field of its own; the Owner is the
  portfolio's.
- No sharing, no sign-in, no reminders outside the app, no money
  fields, no attached documents, no printing except through the PDF.
- The PDF and the workbook were opened by Windows' own PDF engine and
  by Excel 16 with no repair prompt. Adobe Acrobat and browser viewers
  were not tried.
- **A project's color.** Project Details still has its Color box and
  the file still keeps the color. Nothing on screen
  shows it: the Portfolio page wears the group's dot in its place.
- **The toolbar at the left.** One column of its 24 buttons is 917
  units tall. In a window under about 1,000 units high (an estimate
  from that measure and the bars above and below it) the column wraps
  into a second; at 620 high it stands 13 and 11. The toolbar has two
  places only, Top and Left.
- **A new row's name.** A row made by Add Task, Add Group or Add
  Milestone keeps the name "New task", "New group" or "New milestone"
  until you name it.
- **A hard stop on the timeline.** A task with a hard stop is drawn as
  any task is, with its due flag at its end; nothing on the bar says
  the stop is hard. Its page does. The table and the exports have no
  Hard Stop or Calendar days column.
- **Calendar days without a hard stop** are a way to type the length.
  They are saved as working days and are not kept.
- **A late dependency and a hard stop.** A hard stop does not pull
  what the task waits on. Where that ends too late, the task runs
  past its due date and is flagged Will miss.
- **A milestone in a stack.** Its occurrence still to come is the
  same open outline, one day wide, on the day it would fall.
- **"Earliest start"** still reads so in the History, in the line
  under the pointer, in the words beside a dragged bar and in the
  Excel workbook's column. The page says Start date.
- **The number's typeface.** A task's number is set in Arial Rounded
  MT Bold, which is read from the machine and is not shipped inside
  the app. On a machine without it the number is drawn in
  Segoe UI Bold, and the bubble and its place are the same.
- **The blue and the red.** The critical blue does not hold
  against the bars' red (1.90 to 1 in Dark, 1.42 to 1 in Light,
  measured), so it never lies on it: a hair of the ground stands
  between. A task that is critical and on hold wears the blue outline
  and Hold's yellow stripes.
- **A task that repeats and the exports.** The PDF draws the
  occurrences that fall inside its own dates; neither export has a
  column that says a task repeats.
- **The save bar and a real file.** How long a save of a large
  portfolio takes was not measured.
