# Welcome

Welcome to the **"C to Rust Migration Book"**!

This course will teach you techniques for migrating C codebases to Rust.\
You'll learn how to maintain a safe mixed C-Rust codebase, incrementally migrate
modules, translate common C idioms to Rust, and use the debugging tools you'll
need when things inevitably break.

We assume prior knowledge of Rust and some C.

You'll build up your knowledge in small, manageable steps. By the end of the
course, you will have solved many exercises and should be prepared to migrate
even larger C codebases to Rust.

## Why FFI matters

Rewriting a large C codebase in one go rarely works. Instead, you migrate it
piece by piece, and for a while C and Rust live in the same program and call
each other. What makes that possible is a _Foreign Function Interface_ (FFI): a
way for code in one language to call functions and use types defined in another.
Nearly every language supports the same one: calling functions as if they were
written in C.

The boundary between the two languages is where most of the difficulty lives.
Rust's compiler can't check the C side, and C doesn't know about Rust's rules,
so everything that crosses has to be described, validated, and owned correctly
by hand. This course starts with the `unsafe` Rust you need to reason about that
boundary, then covers how values cross it, and finally how to move code from one
side to the other.

## Methodology

This course is based on the "learn by doing" principle.\
It has been designed to be interactive and hands-on.

[Mainmatter](https://mainmatter.com/rust-consulting/) developed this course to
be delivered in a classroom setting, over three days: each attendee advances
through the lessons at their own pace, with an experienced instructor providing
guidance, answering questions, and diving deeper into the topics as needed.\
If you'd like to organize a private session for your company, please
[get in touch](https://mainmatter.com/contact/).

You can also take the course on your own, but we recommend you find a friend or
a mentor to help you along the way should you get stuck. You can find solutions
for all exercises in the
[`solutions` branch of the GitHub repository](https://github.com/mainmatter/migrating-c-to-rust/tree/solutions).

## Formats

You can go through the course material
[in the browser](https://mainmatter.com/c-to-rust-migration-book/course/) or
[download it as a PDF file](https://mainmatter.com/assets/c-to-rust-migration-book.pdf),
for offline reading.

## Structure

On the left side of the screen, you can see that the course is divided into
sections. To verify your understanding, each section is paired with an exercise
that you need to solve.

You can find the exercises in the
[companion GitHub repository](https://github.com/mainmatter/migrating-c-to-rust).\
Before starting the course, make sure to clone the repository to your local
machine:

```bash
git clone https://github.com/mainmatter/migrating-c-to-rust
```

We also recommend you work on a branch, so you can easily track your progress
and pull in updates from the main repository, if needed:

```bash
cd migrating-c-to-rust
git checkout -b my-solutions
```

All exercises are located in the `exercises` folder. Each exercise is structured
as a Rust package. The package contains the exercise itself, instructions on
what to do (in `src/lib.rs`), and a test suite to automatically verify your
solution.

### Tools

To work through this course, you'll need:

- [**Rust**](https://www.rust-lang.org/tools/install), installed through
  `rustup`. The repository pins a single nightly in `rust-toolchain.toml`: some
  tools the course uses, such as Miri, only run on nightly, and the date matches
  the one `cheadergen` requires. `rustup` picks it up whenever you run `cargo`
  inside the repository. If it isn't installed yet, run
  `rustup toolchain install` from the repository root.
- _(Optional but recommended)_ An IDE with Rust autocompletion support. We
  recommend one of the following:
  - [RustRover](https://www.jetbrains.com/rust/);
  - [Visual Studio Code](https://code.visualstudio.com) with the
    [`rust-analyzer`](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)
    extension.
- A C compiler. The one provided by your operating system will be good enough.
- **libclang**, which [`bindgen`](https://rust-lang.github.io/rust-bindgen/)
  uses to parse C headers. Many systems already have it; if yours doesn't,
  follow
  [`bindgen`'s requirements page](https://rust-lang.github.io/rust-bindgen/requirements.html).
- [**`cheadergen`**](https://cheadergen.com/getting-started/install.html), which
  generates C headers from Rust code. Install the CLI crate, `cheadergen_cli`
  (`cargo install cheadergen` fails: that crate is the library):

  ```bash
  cargo install --locked cheadergen_cli --version 0.3.3
  ```

- Two extra compilation targets. One exercise type-checks your bindings against
  platforms that disagree with yours, which needs their standard libraries. Run
  this from the repository root, so the targets are added to the pinned
  toolchain:

  ```bash
  rustup target add x86_64-unknown-linux-gnu aarch64-unknown-linux-gnu
  ```

  Nothing is compiled or linked for those targets, so you don't need a cross
  compiler.

### Workshop runner

To verify your solutions, we've also provided a tool to guide you through the
course: the `wr` CLI, short for "workshop runner". Install `wr` by following the
instructions on
[its website](https://mainmatter.github.io/rust-workshop-runner/).

Once you have `wr` installed, open a new terminal and navigate to the top-level
folder of the repository. Run the `wr` command to start the course:

```bash
wr
```

`wr` will verify the solution to the current exercise.\
Don't move on to the next section until you've solved the exercise for the
current one.

> We recommend committing your solutions to Git as you progress through the
> course, so you can easily track your progress and "restart" from a known point
> if needed.

Enjoy the course!

## Authors

This course was written by [Jonas Kruckenberg](https://jonaskruckenberg.de),
Engineering Consultant at [Mainmatter](https://mainmatter.com/rust-consulting/),
[Dax Huiberts](https://daxhuiberts.com/), Artur Jakubiec, and Magnus Markling.\
Jonas Kruckenberg is a systems engineer working on operating systems and
low-level infrastructure. He is the lead author of k23, an experimental
high-reliability operating system. As a TC39 Invited Expert, he helps shape the
future of the web by bringing non-browser perspectives to JavaScript language
standardization.\
Dax Huiberts is a Rust Engineering Consultant with Mainmatter. He has 20 years
of experience building and scaling production systems, and specializes in
turning slow, fragile systems into fast, reliable ones, from
performance-critical Rust to thorough PostgreSQL tuning.\
Artur Jakubiec is a long-time C/C++ engineer and was one of the main developers
of Cubasis. He is now a Rust Engineering Consultant with Mainmatter.\
Magnus Markling has been building software professionally since 2006. He spent
more than a decade on minPension.se, eventually as its lead architect. Over that
time he evolved it from a monolith into a distributed system as it grew from
500,000 to 3.9 million users. More recently he has worked on migrating a large C
codebase to Rust, with a focus on FFI boundaries. He is an independent Rust
engineer working with Mainmatter and runs workshops based on this book.

[Mainmatter](https://mainmatter.com/rust-consulting/) is an engineering
consultancy specializing in Rust. We offer engineering services, training, and
mentorship to companies that aim to migrate from C to Rust or introduce Rust
into an existing codebase.

## License

Copyright © 2024- Mainmatter GmbH (https://mainmatter.com), released under the
[PolyForm-Noncommercial-1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).
