## Date

Monday April 26th - Friday April 30th 2021

## Aim

To bring more people up to speed with more parts of the Idris 2 code base, and so gain momentum in developing all aspects of the project (compiler, libraries, tools, etc)

## Location

Online. Starting point, The Idris Castle on [gather.town](https://gather.town/) - the exact link will be sent to registered participants.
You can register via [EventBrite](https://www.eventbrite.co.uk/e/idris-developers-meeting-april-2021-tickets-149409338353).

## Format

To be decided, and largely improvised. We will meet on Monday morning (10am UK time, which will be 0900 UTC) for an introductory session, and form breakout groups. There will be talks, discussions, coding sessions and time for socialising in the Idris Castle. The programme will evolve and be updated here. If you want to give a talk or propose a discussion topic, please add it below.

### Talks

* A quick tour of the Idris 2 code base (Edwin Brady) (Monday 1AM UTC+1)
* How to use OBS for broadcasting and recording your presentations (Andre Videla) (Monday 2PM UTC+1)
* Programming using runtime irrelevant structures (Guillaume Allais)
* Equational reasoning and rewriting (Ohad Kammar) (Wednesday 10AM UTC+1)
* Telescopic constraint trees (Philippa Cowderoy) (Tuesday 11AM UTC+1)
* Projects in Idris: Writing a Dhall implementation (Alex Humphreys) (Wednesday 11AM UTC+1)
* Proof-Carrying Refactorings: Sound Refactoring for Haskell via Dependent Types (Chris Brown)

### Discussion

* Libraries and packaging (Edwin Brady)
* Q&A - Is there a project you'd like to work on, but don't know where to start? A bit of the Idris design you'd like to know more about? (Edwin Brady + any other volunteers)

### Project ideas

Some things you might choose to work on during the week (please add any you can think of):

* Documentation generation (e.g. automatically generating HTML - we don't have any online documentation for the standard libraries yet in Idris 2!)
* Editor modes and related support (semantic highlighting, support for VS Code, Atom, etc)
* Implementing a separate REPL, with command history, tab completion, etc
* Improving user facing documentation in `docs/`
* Cataloguing 'Advanced Idris2' tips & tricks
* Separate compilation
* Idris2 profiler and debugger
* Universe level checking/constraint-solver
* Missing IDE-mode commands (anything that's `todoCmd` in [REPL.idr](https://github.com/idris-lang/Idris2/blob/master/src/Idris/IDEMode/REPL.idr))
* Improve the test suite to automatically detect fixed issues
* Fixing existing issues

## Show and Tell

Tell us what you did during the week (Friday 3PM UTC+1).  Add your name here if you have something you want to show, any time before the start.

* Alex Humphreys - demo the [Dhall implementation](https://github.com/alexhumphreys/idrall).
* Matt Polzin - _Very_ preliminary Case Tree optimization work.
* Johann Rudloff - HTML Documentation: Demo and next steps
* Giuseppe Lomurno (ShinKage) - demo of the Idris2-LSP project
* Matus Tejiscak (ziman) - separate code generation
* John Mager (claymager) - demo of `idris2-pkgs` and request for packages
* Guillaume Allais (gallais) - demo of semantic highlighting

## Participants/Registration

If you plan to attend, please list your name (and/or github username) below, so that we have a rough idea how many people to expect. You can register [here, via EventBrite](https://www.eventbrite.co.uk/e/idris-developers-meeting-april-2021-tickets-149409338353) - registration is free, and the only purpose of that will be to send the location to registered participants. Please also consider adding your timezone, so that we can avoid scheduling too many things when people are asleep. Participants are reminded that we expect the [Idris Community Standards](https://www.idris-lang.org/pages/community-standards.html) to be upheld throughout.

**NOTE** If you're registering after seeing this message - we've sent the location details to participants already, but we'll resend it the day before the meeting so that you still know where to go!

* Edwin Brady, edwinb, UK: UTC +01:00
* Joey Eremondi, JoeyEremondi, Vancouver: UTC -7:00 (likely a problematic time zone so don't schedule around me)
* Ohad Kammar, ohad, UK: UTC +01:00
* Conor Mc Bride, pigworker, UK: UTC +01:00
* Michael Messer, michaelmesser, UTC -06:00
* Ruslan Feizerahmanov, Russoul, Moscow: UTC +03:00
* Fabián Heredia, fabianhjr, Mexico City: UTC-6 (Note: Daylight Savings Time +1 on April 4th)
* Donovan Crichton, donovancrichton, Canberra: UTC +11:00 (Don't schedule around me either)
* Stefan Höck, stefan-hoeck, Zurich: UTC +02:00 (this is during school holidays of our children, but I'll try to show up)
* Jan de Muijnck-Hughes, jfdm, UK: UTC +01:00
* Denis Buzdalov, buzden, Moscow: UTC +03:00
* Guillaume Allais, gallais, UK: UTC +01:00
* Kamil Shakirov, ska80, Bishkek: UTC +06:00 (please, don't schedule around me, not even sure if I can make it, but would still like to join when I can)
* Christian Rasmussen, chrrasmussen, Norway: UTC +02:00
* Alex Gryzlov, clayrat, Madrid: UTC +02:00
* Timmy Jose, timmyjose, Bangalore: UTC +05:30
* Johann Rudloff, cypheon, Berlin: UTC +02:00
* Guillaume Andrieu, glmxndr, France: UTC +02:00
* Jonathan Chan, ionathanch, Vancouver: UTC -7:00
* Mateusz Sobieszek, m5zs7k, PL: UTC +01:00
* Alex Humphreys, alexhumphreys, Berlin: UTC +02:00
* Alex Dikelsky, AlexDikelsky, Iowa: UTC -06:00
* Andor Penzes, andorp, London: UTC +01:00
* Simon Génier, kolmogorov-fan-account, Montréal: UTC -05:00
* Andre Videla, andrevidela, UK: UTC +01:00
* Mathew Polzin, mattpolzin, PST: UTC -08:00
* Tesla Zhang, ice1000, China: UTC +08:00
* Thomas Hansen, CodingCellist, EU: UTC +02:00
* Jesse Abadilla, nothingnesses, UK: UTC +01:00
* Janus Troelsen, ysangkok, CDT: UTC -5:00
* Pavel Turyanskiy, cmcma20, Novosibirsk: UTC +07:00
* Philippa Cowderoy, flippac, UK: UTC +01:00
* Adam Harries, AdamHarries, UK: UTC +01:00
* Ranko Sredojevic, radoye, PST: UTC -08:00
* Giuseppe Lomurno, ShinKage, Italy: UTC +02:00
* Aaron Lebahn, alebahn, CDT: UTC -05:00
* Matus Tejiscak, ziman, CEST: UTC +02:00
* Jake Elituv, jakeelituv, Montréal: UTC -04:00
* Jeffrey Young, doyougnu, PST: UTC -08:00
* Nicolas Biri, berewt, EU: UTC +02:00
* John Mager, claymager, EDT: UTC -04:00
* Vladimir Marko, VladimirMarko, CH: UTC +01:00
* Yuan Ji, jiwhiz, Edmonton, UTC -6:00
* Jose A Ortega, jaor, UK: UTC +01:00
* Amadeusine, amadeusine,
* Andreas Rasmusson, ara4711, CEST: UTC +2:00
* Andrés Rodríguez, mixedCase, UTC -03:00
* onai (several attendees), UTC -07:00
* Rodrigo B. de Oliveira, bamboo, UTC -03:00
* Michiel Derveeuw, mderveeuw, CEST: UTC +02:00
* Fredrik Nordvall Forsberg, FredrikNordvallForsberg, UK: UTC +01:00
* Dejan Milicic, DejanMilicic, CEST: UTC +02:00
* Jens Petersen, juhp, SG: UTC +08:00
* Chris Brown, chrisb, St Andrews: UTC +01:00
* Paul Hendry, polendri, Ottawa: UTC -04:00
* Nick Camillone, camillone, USA(TX): UTC -5:00
* Uma Zalakain, umazalakain, UK: UTC +01:00
* Dávid Kosztka, Nonius, NL: UTC +02:00