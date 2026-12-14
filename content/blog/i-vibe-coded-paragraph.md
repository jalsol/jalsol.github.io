---
title: "I Have No Battery and I Must Render"
description: "Would I keep Backend and IUIPages? Follow one task checkbox to the database."
date: 2026-12-11
extra:
    add_toc: true
taxonomies:
    tags: ["english", "programming", "software engineering", "ai"]
---

**UPDATE**: Yang got ✨ ***<span style="background: linear-gradient(90deg, #c32632, #a54700, #7b6200, #287640, #1764b0, #663bb3, #a02b78); background-clip: text; color: transparent">unbelievably butthurt</span>*** ✨ over this. He refused to leave his anti-AI echo chamber. He selectively hears what he wants to hear, even if [the research series he cited stopped fitting his narratives][metr-progress]. Below is a quote from him:

> yes, ive heard about it. no, i dont care.

Look. He hates AI the same way as arts people do. I'm into arts so I get that. However, programming is more craft than art. **I condemn the use of AI to forge arts, but not for crafts.**

This blog is probably the only one from mine that's 99% written by AI (for entertainment, but still under my supervision). I don't intend to have AI writing for me in the foreseeable future.

## Why?

Yang built Paragraph. A local notes app. “Fully human written, baby!” He made a plan. He wrote a post. He wrote the code by hand. One class got 32 methods. Old rows can wipe out new edits. SQLite came from 2011.

He calls it AI slop. I found human slop. The badge can’t fix the code.

I made an OpenSpec plan. I gave it to an AI. It wrote the OCaml app. It wrote the tests. It ran them. It even wrote this post. What does the next fix cost? That’s what I care about. And yes, I had more fun. [Yang’s first post][announce] · [My plan][plan]

His release post opens with a study. Fine, here’s mine.

> Ellis and Ward (2025) asked 48 developers to do six tasks each in a stack they hadn’t used before, three with AI and three without. The median time was 52 minutes with AI and 58 without. On a clean checkout, 118 of 144 submissions built with AI, compared with 99 of 144 without it. [Ellis, M., & Ward, T. (2025). *Learning unfamiliar software tools with AI assistance*. Centre for Software Practice.](https://www.youtube.com/watch?v=dQw4w9WgXcQ)

Sorry, I made up the study. The AI can invent a citation. The human can invent engineering.

## What METR didn’t measure

The anti-AI crowd keeps waving METR’s 19% slowdown around. Read the date. Early 2025. Sixteen devs. Repos they knew well. Mostly Claude 3.5 and 3.7. By November 2026, METR saw much better results on coding tests. Want to talk about today’s tools? Test today’s tools. [Original study][metr-paper] · [METR’s November update][metr-progress]

Can AI help you learn a new stack? That’s Yang’s question. Give the devs a new bug a week later. Can they fix it on their own? METR never ran that test. The follow-up had its own hole. Some devs left out jobs where they thought AI would help. METR called the estimate shaky. Yang takes the 4%. Turns it into five minutes. Asks if you can afford the tokens. [METR follow-up][metr-follow-up] · [Yang’s release post][alpha]

I’ll take the help. I got a working app fast. I checked what mattered. What does one checkbox write to disk? Still had time to touch grass.

## How Backend got so big

Open `backend.h`. SQLite. Cached rows. ID maps. Load flags. Then the theme. The open item. The graph layout. Give each screen a `Backend*`. Now it can reach all of that. Go on. Change one thing. [Backend header][backend] · [App setup and theme][cpp-loop]

Read, update, find, add, delete, rebuild, get, open. Eight jobs. Four kinds of row. Thirty-two public methods. We haven’t even got to the theme. The `Backend` is a junk drawer. A screen finds a row. Edits it. Sets `updated`. Later it calls `update_tasks()`. Tell, don’t ask. Let the owner of the row make the change. [Backend interface][backend] · [Tell, Don’t Ask][tell] · [Task list write][task-list-write]

The read loops already disagree. Tasks hit an error. They call it the end of the list. Projects can keep trying. In mine, one loop. Each table says how to read its fields. The loop handles errors. [Task read][tasks] · [Project read][projects] · [OCaml query][query]

A Python/Django dev walks into C++. Out comes a `Backend` with 32 methods. The checkbox can wipe out your new title. Fully human, baby. [Yang’s CV, p. 4][yang-cv] · [Task update][task-update]

## IUIPages can change a task before the store sees it

One class. Every screen. Eight page draws. Four detail draws. One shared `Backend*`. One page even has a name and no code. Any page can reach any method. Any row, too. Tell, don’t ask. The checkbox can say what changed. [Pages header][pages] · [Tell, Don’t Ask][tell]

Pick a project in the inspector. The page changes the row through a pointer. SQLite hasn’t seen it yet. The task list can change that same row. Then `update_tasks()` runs. It gets whatever the last screen left there. [Project picker][picker] · [Task list write][task-list-write]

In mine, the form sends the edited row to `Store`. The write goes through. Then the app refreshes. [OCaml editor][editor]

## Would I keep either class?

Cut `Backend` down to a `Store`. Open SQLite. Read rows. Write rows. Close it. The window keeps the theme and the open item. The graph view keeps the node positions. [OCaml store interface][store-interface]

Delete `IUIPages`. Use plain functions. Pass in the data to draw. Give them a way to send an edit. A checkbox has no business getting the whole backend. [OCaml view wiring][selection]

## The UUID isn’t a UUID

A v4 UUID. 128 bits. 122 at random. Four for the version. Two for the variant. The schema still has `uuid_generate_v4()` in a comment. Left over from Postgres. Yang’s code comes from Stack Overflow. “If you just want something random.” It picks 32 hex digits at random. Adds four dashes. Only one in 64 gets the v4 bits right. [Postgres leftovers][postgres] · [Schema][schema] · [Answer][so] · [Generator][uuid] · [RFC 9562][uuid-rfc]

Two machines can make IDs offline. With 122 random bits, they’ll almost never pick the same ID. Yang starts one `mt19937` with a 32-bit seed. Same seed on two installs? Same IDs. Same order. [Generator][uuid]

For offline sync, use an unsigned 128-bit value in the app. A 16-byte `BLOB` in SQLite. Its `INTEGER` stops at 64 bits. Keep the 36-character form for logs and exports. The alpha has one local database. Let SQLite hand out an `INTEGER PRIMARY KEY`. In mine, `type id = int64`. Numbers for `id` and `project_id`. Stop hashing strings. Delete `get_uuid`. [RFC 9562 §6.13][uuid-rfc] · [SQLite row IDs][sqlite-rowid] · [Task struct][task-id] · [ID maps][ids] · [OCaml schema][ocaml-schema] · [OCaml id][ocaml-id]

## Database design, minus the relationships

Yang thanks Lê Thị Nhàn for database design. Takes a shot at the rest of us. I took CS486 too. We got old videos from the pandemic. I asked questions in class. The book got me further.

Here’s a question. A task points to a project. The project is gone. What stops that? No `REFERENCES` clause on `project_id`. It defaults to an empty string. In mine, `NULL` means no project. Got a project ID? The foreign key checks that it exists. [Yang’s data model][alpha] · [My CS486 review][cs486] · [C++ schema][schema] · [OCaml schema and foreign keys][ocaml-schema]

## The happy path is the only path

`init_db` calls `sqlite3_open`. Skips the result. Calls `get_sql`. Runs what comes back. No schema file? `get_sql` returns `""`. `sqlite3_exec("")` says OK. No tables in a new database. No error on screen. Bad path? One line on stderr. The app starts anyway. [Init][init] · [Schema load][get-sql]

`sqlite3_step` gives `get_tasks` a row. It keeps reading. Anything else? Stop the loop. Set `queried_tasks = true`. Keep the short list in the cache. Empty list? Failed read? Same screen. [Read loop][read]

A write returns a `bool`. The pages ignore it. `update_tasks()` in three pages. `add_task()` on the button. `delete_tasks()` after edits. SQLite can say no. The page can clear its dirty flag anyway. The tick stays. Come back later. The change is gone.

One save. Two task edits. I made the second write fail. I opened the database again. The first edit was there. In mine, one save across rows. One transaction. The update checks that one row changed. On failure, roll back. Open the database again. The test checks what stuck. [Save calls][save] · [Add call][add] · [Update loop][update] · [Transaction][transaction] · [Rollback test][rollback-test]

## Copy first, organize never

CMake already fetched raylib, ImGui, and rlImGui. The rest? Copy it in. ImNodes. `imgui_stdlib`. `imguidatechooser`. `imgui_markdown`. SQLite. ImNodes has CMake. `imgui_stdlib` comes with ImGui. For SQLite, `find_package`, `FetchContent`, or vcpkg. What shipped? SQLite `3.7.7.1`. June 28, 2011. Even the last newline is missing. The app misses fifteen years of fixes. [CMake][cmake] · [Fetch][fetch] · [ImNodes][imnodes] · [ImGui stdlib][imgui-stdlib] · [SQLite][sqlite]

One home per library. `third_party/<library>/`. Keep the license there. The version. Its own include path. In Paragraph? Headers in `include/`. Code in `src/lib/`. One big pile. No folder per library. No license per library. No version per library. Good luck with the next update. `.gitattributes` calls it `linguist-generated`. Out of GitHub’s language bar. Still in the app. [CMake][cmake] · [Icons][icons] · [Main][main] · [Icon use][icon-use]

1,415 lines of Font Awesome names. No `.ttf` to draw `ICON_FA_CHECK`. 1,175 lines to draw Markdown. Nothing uses them. The notes editor? Still a TODO. 3,808 lines of app code. 142,809 lines of copies. A few thank-yous in the README. A link to `LICENSE.md`. No `LICENSE.md`. Fully human written, minus the 142,809 lines. The libraries work. The glue has the bugs. [Markdown][markdown] · [TODO][readme-todo] · [Authors][readme-authors] · [License][readme-license]

## The graph needed a canvas

A video led Yang to ImGui. A tutorial led him to raylib. Nice. He’d used raylib in class. For a game. Now open a task. Sit still. The app aims for 60 frames a second. Same text. Same buttons. Still drawing. Must be nice to live on the charger. [Yang’s toolkit choice][alpha] · [Main loop][main]

A desktop event loop can wait. Click. Type. Move the window. Then draw. Keep the widgets between draws. That’s retained mode. Get Unicode right. Let a screen reader find **Done**. Resize the window. Drag it to another screen. Keep the frames steady. Small stuff. Until someone uses the app. [Dear ImGui README][imgui-readme]

Then there’s Qt. Event loop. Unicode. Screen readers. A render loop. Around since 1995. Maybe it needed a better tutorial. [Qt history][qt-history] · [Event loop][qt-events] · [Unicode][qt-unicode] · [Accessibility][qt-accessibility] · [Render loop][qt-render]

I’d draw the graph myself. GTK gives me the forms. Cairo draws the graph in its own area. One view needed a canvas. The whole app got a game loop. [GTK drawing area][gtk-drawing] · [OCaml design][design]

## Marking a task done should change one column

Open a task. From a second connection, change its title. Change its urgency. Back in the old view, tick **Done**. Keep the new title. Keep the new urgency. Mark it done.

Three screens have **Done**. Workspace. Task list. Inspector. All three mark the full row. `update_tasks()` writes the old fields back. Give **Done** its own write. Send the ID. Send the new value. Update the cache once SQLite says yes. Keep the full-row write for other edits. [Workspace][workspace-done] · [Task list][task-list] · [Inspector][inspector-done] · [SQL update][task-update]

In mine, the button sends an ID. `Store.complete_task` changes one column. Then the app reads the rows again. [Completion write][complete] · [Button and refresh][complete-button]

## The blog is the confession

**CMake**

Need a build file? Give AI the project. Run the build. Yang learned CMake by hand. He knew he’d regret how he brought in SQLite. CMake could get the library for him. He copied a 2011 file anyway. [Yang’s blog][alpha]

**Smart pointers**

Smart pointers. Who owns the `Backend`? Who owns the rows? The vector moves. Does your `Task*` still work? Yang has one static raw `Backend*`. Four maps of raw pointers into vectors. Pages borrow those pointers. Then they edit the rows. A smart pointer can show who owns what. A pointer you borrow still needs a rule for how long it’s safe to use. [Smart pointer answer][so-smart] · [Backend][backend]

**The Use of Shell Commands**

Click **Open Data Folder**. Windows gets `ShellExecuteA`. macOS and Linux get `std::system`. The path is in quotes. Shell injection is still possible. The call can freeze the window. Three paths. None checks the result. Qt can do it in one call. `QDesktopServices::openUrl(QUrl::fromLocalFile(...))`. Same call on all three systems. One return value to check. [Settings code][settings] · [Qt docs][qt-open]

## How AI helped me build it

I asked Astra to look past the tools I knew. What works with OCaml 5.4? GTK for forms. Cairo for the graph. A library for the app’s rules. That was the plan. Sol built it. [Model credits][credits] · [OpenSpec design][design]

I asked for “better SWE practices.” Got a CI file. “I'm more focused on the implementation.” Sol dropped the file. Followed the writes. Found the old row that could wipe out new edits. One line from me. A fix and a test from Sol. The fix went in the store. [Completion patch][completion-patch]

> Tất cả kết luận trên đều đặt giả thuyết rằng AI luôn đúng và không bao giờ hiểu sai ý người dùng.

The AI got me wrong. I dropped the CI file. Sean Goedecke calls that being disagreeable. Give AI room to work. Throw out the answer if it misses the point. **Done** changes one field. Keep the new title. Keep the new urgency. Make the test prove it. [Yang’s conclusion][alpha] · [Sean Goedecke][disagreeable] · [Regression test][stale-test]

## The design makes testing hard

Give a rule some data. Check the answer. Draw nothing. Touch no database. In Paragraph, the rules sit inside the code that draws the screen. The same code can save or delete rows. Local `static` filters keep choices from earlier calls. Now the answer can depend on what ran before. All this to test one rule. [Screen rules][cpp-test-screen] · [Database writes][cpp-test-write] · [Screen filters][cpp-test-filters]

The missing tests are a symptom. Four table names. The rest are TODOs. The test build can’t link SQLite on its own. CTest finds zero tests. The release test skips every check and still prints “passed.” That pass is worthless. [C++ backend test][cpp-test] · [Test build][cpp-test-build] · [GitHub workflow][cpp-test-ci]

## How AI helped me test it

Sol put **Next Actions** in one OCaml function. Done? Archived? Still in the inbox? Leave it out. The test gives it four tasks. Only task 3 comes back. I ran the check with no GTK or SQLite. [Next Actions rule][next-actions-rule] · [Rule test][next-actions-test]

The save test uses two database connections. Mark a task done. Check that its new title and urgency stay put. The desktop test clicks through GTK and opens the app again. Both start with fresh data. [Store test][stale-test] · [Desktop completion test][desktop-completion] · [Test commands][test-commands]

## Harder, Better, Faster, Stronger

*(anyone who gets the reference?)*

Yang asks if the time saved is worth the bill. My OCaml rewrite took 20 minutes. Astra made the plan. Sol wrote the code. Yang took a week to design it. A week to code it. I had his app to study. A list of features to borrow. On another run I used DeepSeek. Plan. Code. Review. 90 minutes. 20 million tokens. $0.42. I’d pay that again. [Yang’s timeline][alpha] · [Model credits][credits]

Yang says AI users stop practicing. I read the changes. Followed a write into SQLite. Asked for a test that could catch a lost title. I’d count that as practice. [Store test][stale-test]

## It was fun

I’d bet I had more fun in those 20 minutes. The build. The database. The widgets. I gave those to AI. I picked what to build. Picked what to test. Read the code.

A week of setup buys you a badge. Yang wrote it by hand. Look what he shipped. Thirty-two methods. SQLite from 2011. A cache with no clear owner. I wrote prompts. Read the changes. Ran the tests. Went out to get drunk. Call it slop if you like. I had a good time.

## Outro

I’d rather work on the AI version. Find the rule. Fix it once. Run the test. Call it “AI slop” if you like. What does the next fix cost?

Yang put in the hours. The next person gets to follow the data. Store. Screens. Router. The AI version has a test for the old row bug. Yang’s version still has the bug. I call that human slop.

The badge says fully human. The code says fully human too. That is the problem.

And I had more fun.

## The human touches

Ok this part is completely human. Here are my sketches for the blog:

```
- include/+src/ structure for application
- third party libraries in include/
- CMake? "but with AI I consider it a solved problem"
- uuid is std::string? wtf is that uuid generation?

- refer to: https://martinfowler.com/bliki/TellDontAsk.html
- 8 [read_stmt, update, find, add, delete, rebuild, get, open]
- 4 [area, project, task, resourse]
- 8x4 = 32 methods in one backend?
- same problem with IUIPages
- are Backend and IUIPages even necessary

- don't do migration? only init?
- only happy path handled?
- hardcoded themes?
- why use std::system when can use OS syscall
- could have replaced plenty of the switch cases with array mapping

- fake reference
- use really rapid cadence (comma every 5 words)
- B1 vocab
```

[announce]: https://www.yangtuananh.dev/posts/im_releasing_paragraph
[plan]: https://github.com/jalsol/aigen-paragraph/tree/ea722ef/openspec/changes/rewrite-paragraph-in-ocaml
[alpha]: https://www.yangtuananh.dev/posts/alpha_release_of_paragraph
[metr-paper]: https://arxiv.org/html/2507.09089v2#S4.SS1
[metr-follow-up]: https://metr.org/blog/2026-02-24-uplift-update/
[metr-progress]: https://metr.org/blog/2026-11-20-q4-2026-capability-update/
[yang-cv]: https://www.yangtuananh.dev/YangTuanAnh_English_CV_Academic.pdf
[uuid-rfc]: https://www.rfc-editor.org/rfc/rfc9562.html#section-6.13
[sqlite-rowid]: https://www.sqlite.org/lang_createtable.html#rowid
[cs486]: https://jalsol.github.io/blog/apcs-prof-review/#cs486-introduction-to-database-systems
[imgui-readme]: https://github.com/ocornut/imgui#the-pitch
[gtk-drawing]: https://docs.gtk.org/gtk3/class.DrawingArea.html
[qt-open]: https://doc.qt.io/qt-6/qdesktopservices.html#openUrl
[qt-history]: https://wiki.qt.io/Qt_History
[qt-events]: https://doc.qt.io/qt-6/qguiapplication.html
[qt-unicode]: https://doc.qt.io/qt-6/unicode.html
[qt-accessibility]: https://doc.qt.io/qt-6/accessible.html
[qt-render]: https://doc.qt.io/qt-6/qtquick-visualcanvas-scenegraph.html
[disagreeable]: https://www.seangoedecke.com/you-have-to-be-disagreeable-to-use-ai-well/
[so-smart]: https://stackoverflow.com/questions/106508/what-is-a-smart-pointer-and-when-should-i-use-one
[settings]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/gui/page_settings.cpp#L22
[backend]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/include/core/backend.h#L22
[cpp-loop]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/main.cpp#L33
[tasks]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/core/backend_tasks.cpp#L128
[projects]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/core/backend_projects.cpp#L117
[query]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/lib/store.ml#L12
[tell]: https://martinfowler.com/bliki/TellDontAsk.html
[cpp-graph]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/core/backend_graph.cpp
[router]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/gui/router.cpp#L13
[graph]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/lib/workspace.ml#L137
[graph-refresh]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/bin/paragraph.ml#L354
[pages]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/include/gui/pages.h#L6
[picker]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/gui/page_details/details_task.cpp#L24
[task-list-write]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/gui/page_tasks.cpp#L170
[editor]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/bin/paragraph.ml#L240
[store-interface]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/lib/store.mli
[selection]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/bin/paragraph.ml#L125
[workspace-done]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/gui/page_workspace.cpp#L19
[task-list]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/gui/page_tasks.cpp#L83
[inspector-done]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/gui/page_details/details_task.cpp#L54
[task-update]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/core/backend_tasks.cpp#L26
[complete]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/lib/store.ml#L166
[complete-button]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/bin/paragraph.ml#L336
[task-id]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/include/core/task.h#L16
[ids]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/include/core/backend.h#L32
[schema]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/data/migrations/001_db_init.sql#L45
[postgres]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/data/migrations/001_db_init.sql#L2
[uuid]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/core/utils.cpp#L4
[so]: https://stackoverflow.com/a/58467162
[ocaml-id]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/lib/workspace.ml#L5
[ocaml-schema]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/lib/store.ml#L53
[init]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/core/backend.cpp#L17
[get-sql]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/core/backend.cpp#L7
[read]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/core/backend_tasks.cpp#L128
[save]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/gui/page_tasks.cpp#L170
[add]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/gui/page_tasks.cpp#L8
[update]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/core/backend_tasks.cpp#L26
[transaction]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/lib/store.ml#L39
[rollback-test]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/test/store_test.ml#L207
[sqlite]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/include/sqlite3.h#L110
[cmake]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/CMakeLists.txt#L53
[fetch]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/CMakeLists.txt#L15
[imnodes]: https://github.com/Nelarius/imnodes/blob/master/CMakeLists.txt
[imgui-stdlib]: https://github.com/ocornut/imgui/blob/v1.91.8-docking/misc/cpp/imgui_stdlib.cpp
[icons]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/include/IconsFontAwesome6.h#L1
[icon-use]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/gui/page_tasks.cpp#L85
[main]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/src/main.cpp#L17
[markdown]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/include/imgui_markdown.h#L1
[readme-todo]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/README.md#L12
[readme-authors]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/README.md#L34
[readme-license]: https://github.com/YangTuanAnh/paragraph_cpp/blob/c1a5189/README.md#L43
[credits]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/README.md#L7
[design]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/openspec/changes/rewrite-paragraph-in-ocaml/design.md#L13
[completion-patch]: https://github.com/jalsol/aigen-paragraph/commit/e4ce7b3
[stale-test]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/test/store_test.ml#L235
[desktop-completion]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/test/e2e/desktop.py#L222
[test-commands]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/README.md#L54
[next-actions-rule]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/lib/workspace.ml#L116-L118
[next-actions-test]: https://github.com/jalsol/aigen-paragraph/blob/ea722ef/test/workspace_test.ml#L48-L77
[cpp-test]: https://github.com/YangTuanAnh/paragraph_cpp/blob/3de0563/tests/main.cpp#L12-L30
[cpp-test-build]: https://github.com/YangTuanAnh/paragraph_cpp/blob/3de0563/tests/CMakeLists.txt#L1-L19
[cpp-test-ci]: https://github.com/YangTuanAnh/paragraph_cpp/blob/3de0563/.github/workflows/cmake-single-platform.yml#L11-L57
[cpp-test-screen]: https://github.com/YangTuanAnh/paragraph_cpp/blob/3de0563/src/gui/page_workspace.cpp#L60-L109
[cpp-test-write]: https://github.com/YangTuanAnh/paragraph_cpp/blob/3de0563/src/gui/page_workspace.cpp#L204-L208
[cpp-test-filters]: https://github.com/YangTuanAnh/paragraph_cpp/blob/3de0563/src/gui/page_tasks.cpp#L6-L49
