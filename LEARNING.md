# My Learning Journey

A self-directed journey through computer science — from writing my first programs to understanding the systems beneath them.

## 🧭 My guiding resources

Much of my computer science education has been inspired and guided by two exceptional resources:

<table>
  <tr>
    <td width="50%">
      <strong>📚 <a href="https://teachyourselfcs.com/">Teach Yourself CS</a></strong>
      <br><br>
      My compass for understanding what truly matters in computer science. It has shaped my belief in learning the fundamentals before the abstractions, and in pursuing knowledge that outlasts any particular technology.
    </td>
    <td width="50%">
      <strong>🎓 <a href="https://csdiy.wiki/en/">CS DIY</a></strong>
      <br><br>
      An invaluable collection of university courses, textbooks, and hands-on learning resources. It has helped me navigate the vast landscape of computer science and discover some of the best educational material available.
    </td>
  </tr>
</table>

I'm deeply grateful to the people behind these resources for making high-quality computer science education accessible to anyone with curiosity and the willingness to learn.

## The path so far

```mermaid
flowchart TD
    TCS["📚 Teach Yourself CS"]
    DIY["🎓 CS DIY"]

    TCS -.-> START(("🌱 Start"))
    DIY -.-> START

    START --> JAVA["☕ Programming<br/>Java · Y. Daniel Liang"]

    JAVA --> DSA["🧩 Data Structures & Algorithms<br/>UC Berkeley CS61B"]
    DSA --> ARCH["⚙️ Computer Architecture<br/>UC Berkeley CS61C"]

    JAVA -.- SE["Software Construction<br/>MIT 6.031"]
    DSA -.- ALG["Algorithms, Part I<br/>Princeton University"]

    ARCH --> SYSTEMS["🔧 Systems Programming"]
    ARCH --> WEB["🌐 Web Development"]

    SYSTEMS --> CSAPP["Computer Systems<br/>CMU 15-213 · CS:APP"]
    SYSTEMS --> N2T["Hardware & Software<br/>Nand to Tetris"]

    CSAPP --> LOW["C · C++ · Assembly<br/>K. N. King · Stanford CS106L"]
    N2T --> LOW

    LOW --> SYSP["Built:<br/>x86-64 Web Server<br/>RISC-V ANN · RISC-V CPU"]

    SYSTEMS -.- LINUX["Linux & Infrastructure<br/>Berkeley Sysadmin DeCal<br/>OverTheWire Bandit"]
    LINUX --> SECURITY["🔐 Computer Security<br/>pwn.college"]

    WEB --> JS["JavaScript<br/>Eloquent JavaScript · JavaScript30"]
    JS --> UI["Frontend & Mobile UI<br/>UW-Madison CS571"]
    UI --> FSO["Full Stack Open<br/>University of Helsinki"]

    UI -.- WEBP["Built:<br/>Memory Sequence<br/>Frontend Mentor · Pomocode"]

    FSO --> NOW["📍 I AM HERE<br/>TypeScript · Node.js · Express<br/>MongoDB · Building Figmouse"]

    SYSP -.-> NEXT["2027 UPCOMING: Beyond the abstractions<br/>Operating Systems · Networking"]
    NOW -.-> NEXT

    NEXT -.-> FUTURE["✦ Keep exploring<br/>Compilers · Databases<br/>Computing & Medicine"]

    %% Clickable nodes
    click TCS "https://teachyourselfcs.com/" "Explore Teach Yourself CS" _blank
    click DIY "https://csdiy.wiki/en/" "Explore CS DIY" _blank

    click JAVA "https://github.com/HsHs-dev/java-hangman" "A small Java project from my early programming journey" _blank
    click DSA "https://github.com/HsHs-dev/UCB-CS61B" "View my CS61B coursework" _blank
    click ARCH "https://github.com/HsHs-dev/UCB-CS61C" "View my CS61C coursework" _blank
    click SE "https://github.com/HsHs-dev/MIT-Software-Construction-6.031" "View my MIT 6.031 coursework" _blank
    click ALG "https://github.com/HsHs-dev/Algorithms" "View my Princeton Algorithms coursework" _blank

    click SYSTEMS "https://github.com/HsHs-dev/x86-64-webserver" "Explore my systems programming work" _blank
    click CSAPP "https://github.com/HsHs-dev/ICS-15-213-2015" "View my CS:APP coursework" _blank
    click N2T "https://github.com/HsHs-dev/From-Nand-to-Tetris" "View my Nand to Tetris work" _blank
    click LOW "https://github.com/HsHs-dev/Stanford-CS106L" "View my C/C++ learning path" _blank
    click SYSP "https://github.com/HsHs-dev/x86-64-webserver" "Explore my systems projects" _blank
    click LINUX "https://github.com/HsHs-dev/SysadminDeCal" "View my Linux & infrastructure coursework" _blank
    click SECURITY "https://pwn.college/hacker/hshs-dev" "Explore my pwn.college profile" _blank

    click WEB "https://github.com/HsHs-dev/UW-Madison-CS571" "Explore my web development learning" _blank
    click JS "https://github.com/HsHs-dev/javascript30" "View my JavaScript practice" _blank
    click UI "https://github.com/HsHs-dev/UW-Madison-CS571" "View my frontend coursework" _blank
    click FSO "https://github.com/HsHs-dev/fullstack-open" "View my Full Stack Open coursework" _blank
    click WEBP "https://github.com/HsHs-dev/react-memory-game" "Explore my web projects" _blank
    click NOW "https://github.com/HsHs-dev/Typescript-Full-Stack-Open" "See where I am now" _blank

    %% Styles
    classDef guide fill:#302B44,stroke:#C4B5FD,color:#E9DDFF,stroke-width:1.5px,stroke-dasharray:4 4
    classDef start fill:#193B36,stroke:#56D8BE,color:#E6FFF8,stroke-width:2px
    classDef core fill:#263748,stroke:#79B8FF,color:#E6F1FF,stroke-width:1.5px
    classDef systems fill:#342E45,stroke:#C4B5FD,color:#F0E7FF
    classDef web fill:#203D46,stroke:#79DDEB,color:#E0FAFF
    classDef extra fill:#252B35,stroke:#8B949E,color:#C9D1D9,stroke-dasharray:4 4
    classDef security fill:#3D2638,stroke:#F472B6,color:#FCE7F3,stroke-width:1.5px
    classDef current fill:#244B39,stroke:#7EE787,color:#E0FFE5,stroke-width:3px
    classDef future fill:#29283C,stroke:#A78BFA,color:#E9DDFF,stroke-dasharray:5 5

    class TCS,DIY guide
    class START start
    class JAVA,DSA,ARCH core
    class SYSTEMS,CSAPP,N2T,LOW,SYSP systems
    class WEB,JS,UI,FSO,WEBP web
    class SE,ALG,LINUX extra
    class SECURITY security
    class NOW current
    class NEXT,FUTURE future
```

<sub>A map of my learning, not a finished checklist. Some paths overlap, some are still being explored, and there is always more to discover.</sub>

Every course and repository is listed by domain on [my profile](https://github.com/HsHs-dev).
