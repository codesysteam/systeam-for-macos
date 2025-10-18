# About macOS

This document provides a comprehensive overview of macOS, Apple's operating system for its Macintosh line of computers. It covers its history, architecture, key features, and information for both users and developers.

---

## 🇺🇸 English

### 1. Introduction

macOS (formerly Mac OS X and then OS X) is a series of proprietary graphical operating systems developed and marketed by Apple Inc. It is the primary operating system for Apple's Mac computers. It is known for its elegant user interface (Aqua), powerful UNIX-based foundation (Darwin), and tight integration with Apple's hardware and software ecosystem.

### 2. History

- **Origins**: macOS originated from NeXTSTEP, an object-oriented, multitasking operating system developed by Steve Jobs's company NeXT after he left Apple in 1985.
- **Mac OS X**: After Apple acquired NeXT in 1997, Mac OS X was developed, combining the stability and power of NeXTSTEP's UNIX foundation with the user-friendliness of the classic Mac OS.
- **Intel Transition & OS X**: In 2005, Apple announced the transition from PowerPC to Intel processors, a move that allowed Macs to run Windows natively. The "Mac" was dropped from the name, becoming "OS X" in 2012.
- **macOS & Apple Silicon**: In 2016, the name was changed to "macOS" to align with Apple's other operating systems (iOS, watchOS, tvOS). In 2020, Apple began transitioning its Mac line from Intel processors to its own custom-designed ARM-based processors, known as Apple Silicon.

### 3. System Architecture

macOS has a layered architecture:

- **Application Layer**: Includes user-facing applications like Finder, Safari, Mail, and third-party apps.
- **Application Frameworks**: High-level frameworks that developers use to build applications.
  - `Cocoa`: The native object-oriented API for building Mac apps (using Objective-C or Swift).
  - `SwiftUI`: A modern, declarative UI framework for all Apple platforms.
- **Core Frameworks / Graphics & Media**: Lower-level services and technologies.
  - `Metal`: Apple's high-performance API for GPU-accelerated graphics and compute.
  - `Core Animation`, `Core Audio`, `Core ML` (Machine Learning).
- **Darwin (Core OS)**: The core of macOS. It is a free and open-source Unix-like operating system.
  - **XNU Kernel**: A hybrid kernel that combines components of the Mach microkernel and FreeBSD's kernel. It manages the processor, memory, and other low-level tasks.
  - **Command-Line Environment**: Provides a powerful and familiar environment for developers coming from other Unix-like systems (includes shells like `zsh` and standard Unix utilities).

### 4. Key Features for Users

- **Aqua GUI**: The graphical user interface of macOS, characterized by its fluid animations, transparency, and consistent design language.
- **The Dock**: A signature element for launching and switching between applications.
- **Finder**: The default file manager and graphical user interface shell.
- **Mission Control**: Provides a bird's-eye view of all open windows, desktops, and full-screen apps.
- **Spotlight**: A system-wide search feature for finding files, apps, emails, and more.
- **Time Machine**: An integrated backup solution that automatically backs up all files.
- **Ecosystem Integration**: Seamless continuity with other Apple devices via features like Handoff, AirDrop, Universal Clipboard, and Sidecar.
- **Security**: Robust built-in security features, including Gatekeeper, FileVault encryption, System Integrity Protection (SIP), and a sandboxed application environment.

### 5. For Developers

- **Xcode**: The integrated development environment (IDE) for developing software on Apple platforms. It includes a code editor, debugger, and interface builder.
- **Swift**: A modern, fast, safe, and interactive programming language developed by Apple.
- **Objective-C**: The legacy object-oriented language used for macOS and iOS development.
- **Terminal & zsh**: A powerful command-line interface with Z shell as the default.
- **Homebrew**: A popular third-party package manager for installing command-line tools and software not available from Apple.

---

## 🇨🇳 中文 (简体)

### 1. 简介

macOS（前身为 Mac OS X 和 OS X）是由苹果公司开发和销售的专有图形操作系统系列，是苹果 Mac 电脑的主要操作系统。它以其优雅的用户界面（Aqua）、强大的基于UNIX的基础（Darwin）以及与苹果硬件和软件生态系统的紧密集成而闻名。

### 2. 发展历史

- **起源**: macOS 源于 NeXTSTEP，这是史蒂夫·乔布斯于1985年离开苹果后，其公司 NeXT 开发的一款面向对象的多任务操作系统。
- **Mac OS X**: 1997年苹果收购NeXT后，开发了 Mac OS X。它结合了 NeXTSTEP 的 UNIX 基础所带来的稳定性和强大功能，以及经典 Mac OS 的用户友好性。
- **转向 Intel 处理器与 OS X**: 2005年，苹果宣布从 PowerPC 转向 Intel 处理器，这一举措使 Mac 能够原生运行 Windows。2012年，名称中的“Mac”被去掉，正式更名为“OS X”。
- **macOS 与 Apple Silicon**: 2016年，为与其他苹果操作系统（iOS, watchOS, tvOS）的命名保持一致，名称更改为“macOS”。2020年，苹果开始将其 Mac 产品线从 Intel 处理器转向自研的、基于 ARM 架构的处理器，即 Apple Silicon。

### 3. 系统架构

macOS 采用分层架构：

- **应用层**: 包括面向用户的应用程序，如访达（Finder）、Safari、邮件以及第三方应用。
- **应用框架层**: 开发者用于构建应用程序的高级框架。
  - `Cocoa`: 用于构建 Mac 应用的原生面向对象API（使用 Objective-C 或 Swift）。
  - `SwiftUI`: 一个适用于所有苹果平台的现代化、声明式UI框架。
- **核心框架 / 图形与媒体层**: 底层的服务与技术。
  - `Metal`: 苹果用于 GPU 加速图形和计算的高性能 API。
  - `Core Animation`, `Core Audio`, `Core ML` (机器学习)。
- **Darwin (核心操作系统)**: macOS 的核心，是一个免费开源的类Unix操作系统。
  - **XNU 内核**: 一个混合内核，结合了 Mach 微内核和 FreeBSD 内核的组件。它负责管理处理器、内存和其他底层任务。
  - **命令行环境**: 为来自其他类Unix系统的开发者提供了一个强大而熟悉的环境（包括 `zsh` 等 shell 和标准的 Unix 工具）。

### 4. 面向用户的核心功能

- **Aqua GUI**: macOS 的图形用户界面，以其流畅的动画、透明效果和一致的设计语言为特点。
- **程序坞 (The Dock)**: 用于启动和切换应用程序的标志性元素。
- **访达 (Finder)**: 默认的文件管理器和图形用户界面外壳。
- **调度中心 (Mission Control)**: 提供所有打开的窗口、桌面和全屏应用的鸟瞰视图。
- **聚焦搜索 (Spotlight)**: 一个系统级的搜索功能，可用于查找文件、应用、邮件等。
- **时间机器 (Time Machine)**: 一个集成的备份解决方案，可自动备份所有文件。
- **生态系统集成**: 通过 Handoff（接力）、AirDrop（隔空投送）、Universal Clipboard（通用剪贴板）和 Sidecar（随航）等功能，与其他苹果设备实现无缝连续性。
- **安全性**: 强大的内置安全功能，包括 Gatekeeper（门禁）、FileVault（文件保险箱）加密、系统完整性保护（SIP）和沙盒化的应用环境。

### 5. 面向开发者的信息

- **Xcode**: 用于在苹果平台上开发软件的集成开发环境（IDE），包含代码编辑器、调试器和界面构建器。
- **Swift**: 由苹果开发的现代化、快速、安全的交互式编程语言。
- **Objective-C**: 用于 macOS 和 iOS 开发的传统面向对象语言。
- **终端 & zsh**: 强大的命令行界面，默认使用 Z shell。
- **Homebrew**: 一个流行的第三方包管理器，用于安装苹果未提供的命令行工具和软件。

---

## 🇯🇵 日本語

### 1. はじめに

macOS（旧称: Mac OS X、OS X）は、Apple Inc.が開発・販売するプロプライエタリなグラフィカルオペレーティングシステム（OS）のシリーズです。AppleのMacコンピュータの主要なOSであり、そのエレガントなユーザーインターフェース（Aqua）、強力なUNIXベースの基盤（Darwin）、そしてAppleのハードウェアおよびソフトウェアエコシステムとの緊密な連携で知られています。

### 2. 歴史

- **起源**: macOSの起源は、スティーブ・ジョブズが1985年にAppleを去った後、彼の会社であるNeXTで開発されたオブジェクト指向のマルチタスクOS「NeXTSTEP」にあります。
- **Mac OS X**: 1997年にAppleがNeXTを買収した後、NeXTSTEPのUNIX基盤がもたらす安定性とパワーを、クラシックMac OSの使いやすさと融合させたMac OS Xが開発されました。
- **Intelへの移行とOS X**: 2005年、AppleはPowerPCからIntelプロセッサへの移行を発表し、これによりMacはWindowsをネイティブで実行できるようになりました。2012年には名称から「Mac」が外され、「OS X」となりました。
- **macOSとApple Silicon**: 2016年、他のApple製OS（iOS, watchOS, tvOS）との命名規則を統一するため、「macOS」に名称が変更されました。2020年には、Mac製品ラインをIntelプロセッサから自社設計のARMベースプロセッサ「Apple Silicon」へと移行を開始しました。

### 3. システムアーキテクチャ

macOSは階層的なアーキテクチャを採用しています。

- **アプリケーション層**: Finder、Safari、メールなどのユーザー向けアプリケーションやサードパーティ製アプリが含まれます。
- **アプリケーションフレームワーク層**: 開発者がアプリケーションを構築するために使用する高レベルのフレームワーク。
  - `Cocoa`: Macアプリを構築するためのネイティブなオブジェクト指向API（Objective-CまたはSwiftを使用）。
  - `SwiftUI`: すべてのAppleプラットフォームに対応した、モダンで宣言的なUIフレームワーク。
- **コアフレームワーク / グラフィックス＆メディア層**: 低レベルのサービスと技術。
  - `Metal`: GPUアクセラレーションによるグラフィックスと計算のためのAppleの高性能API。
  - `Core Animation`, `Core Audio`, `Core ML` (機械学習)。
- **Darwin（コアOS）**: macOSの中核をなす、無料でオープンソースのUnixライクなOS。
  - **XNUカーネル**: MachマイクロカーネルとFreeBSDカーネルのコンポーネントを組み合わせたハイブリッドカーネル。プロセッサ、メモリ、その他の低レベルタスクを管理します。
  - **コマンドライン環境**: 他のUnixライクなシステムから来た開発者にとって、強力で馴染み深い環境を提供します（`zsh`などのシェルや標準的なUnixユーティリティを含む）。

### 4. ユーザー向けの主要機能

- **Aqua GUI**: 流れるようなアニメーション、透明効果、一貫したデザイン言語が特徴のmacOSのグラフィカルユーザーインターフェース。
- **Dock**: アプリケーションの起動や切り替えを行うための象徴的な要素。
- **Finder**: デフォルトのファイルマネージャ兼グラフィカルユーザーインターフェースシェル。
- **Mission Control**: 開いているすべてのウィンドウ、デスクトップ、フルスクリーンアプリを俯瞰的に表示します。
- **Spotlight**: ファイル、アプリ、メールなどを検索するためのシステムワイドな検索機能。
- **Time Machine**: すべてのファイルを自動的にバックアップする統合バックアップソリューション。
- **エコシステム連携**: Handoff、AirDrop、ユニバーサルクリップボード、Sidecarなどの機能を通じて、他のAppleデバイスとシームレスに連携。
- **セキュリティ**: Gatekeeper、FileVault暗号化、システム整合性保護（SIP）、サンドボックス化されたアプリケーション環境など、堅牢な組み込みセキュリティ機能。

### 5. 開発者向け情報

- **Xcode**: Appleプラットフォーム上でソフトウェアを開発するための統合開発環境（IDE）。コードエディタ、デバッガ、インターフェースビルダーが含まれます。
- **Swift**: Appleが開発した、モダンで高速、安全かつインタラクティブなプログラミング言語。
- **Objective-C**: macOSおよびiOS開発で使用されてきたレガシーなオブジェクト指向言語。
- **ターミナル & zsh**: Zシェルをデフォルトとする強力なコマンドラインインターフェース。
- **Homebrew**: Appleが提供していないコマンドラインツールやソフトウェアをインストールするための人気のサードパーティ製パッケージマネージャ。

---

## 🇰🇷 한국어

### 1. 소개

macOS(이전 명칭: Mac OS X 및 OS X)는 Apple Inc.가 개발하고 판매하는 사유 그래픽 운영 체제 시리즈입니다. Apple의 Mac 컴퓨터를 위한 주요 운영 체제로, 우아한 사용자 인터페이스(Aqua), 강력한 UNIX 기반의 토대(Darwin), 그리고 Apple의 하드웨어 및 소프트웨어 생태계와의 긴밀한 통합으로 잘 알려져 있습니다.

### 2. 역사

- **기원**: macOS의 기원은 1985년 스티브 잡스가 Apple을 떠난 후 그의 회사인 NeXT에서 개발한 객체 지향 멀티태스킹 운영 체제인 NeXTSTEP에서 비롯되었습니다.
- **Mac OS X**: 1997년 Apple이 NeXT를 인수한 후, NeXTSTEP의 UNIX 기반이 제공하는 안정성과 강력함에 클래식 Mac OS의 사용자 친화성을 결합한 Mac OS X가 개발되었습니다.
- **Intel 전환 및 OS X**: 2005년, Apple은 PowerPC에서 Intel 프로세서로의 전환을 발표했으며, 이로 인해 Mac에서 Windows를 네이티브로 실행할 수 있게 되었습니다. 2012년에는 이름에서 'Mac'이 빠지고 'OS X'으로 변경되었습니다.
- **macOS와 Apple Silicon**: 2016년, 다른 Apple 운영 체제(iOS, watchOS, tvOS)와의 명명 규칙을 통일하기 위해 'macOS'로 이름이 변경되었습니다. 2020년부터 Apple은 Mac 제품군을 Intel 프로세서에서 자체 설계한 ARM 기반 프로세서인 'Apple Silicon'으로 전환하기 시작했습니다.

### 3. 시스템 아키텍처

macOS는 계층적 아키텍처를 가집니다.

- **응용 프로그램 계층**: Finder, Safari, Mail과 같은 사용자용 응용 프로그램 및 서드파티 앱을 포함합니다.
- **응용 프로그램 프레임워크**: 개발자가 응용 프로그램을 빌드하는 데 사용하는 고수준 프레임워크입니다.
  - `Cocoa`: Mac 앱을 빌드하기 위한 네이티브 객체 지향 API (Objective-C 또는 Swift 사용).
  - `SwiftUI`: 모든 Apple 플랫폼을 위한 현대적이고 선언적인 UI 프레임워크.
- **코어 프레임워크 / 그래픽 및 미디어**: 저수준 서비스 및 기술입니다.
  - `Metal`: GPU 가속 그래픽 및 컴퓨팅을 위한 Apple의 고성능 API.
  - `Core Animation`, `Core Audio`, `Core ML` (머신 러닝).
- **Darwin (코어 OS)**: macOS의 핵심으로, 무료 오픈 소스 Unix 계열 운영 체제입니다.
  - **XNU 커널**: Mach 마이크로커널과 FreeBSD 커널의 구성 요소를 결합한 하이브리드 커널. 프로세서, 메모리 및 기타 저수준 작업을 관리합니다.
  - **명령줄 환경**: 다른 Unix 계열 시스템에서 온 개발자들에게 강력하고 친숙한 환경을 제공합니다 (`zsh`와 같은 셸 및 표준 Unix 유틸리티 포함).

### 4. 사용자를 위한 주요 기능

- **Aqua GUI**: 유려한 애니메이션, 투명 효과, 일관된 디자인 언어가 특징인 macOS의 그래픽 사용자 인터페이스.
- **Dock**: 응용 프로그램을 실행하고 전환하기 위한 상징적인 요소.
- **Finder**: 기본 파일 관리자이자 그래픽 사용자 인터페이스 셸.
- **Mission Control**: 열려 있는 모든 창, 데스크톱, 전체 화면 앱을 한눈에 볼 수 있는 기능을 제공합니다.
- **Spotlight**: 파일, 앱, 이메일 등을 찾기 위한 시스템 전반의 검색 기능.
- **Time Machine**: 모든 파일을 자동으로 백업하는 통합 백업 솔루션.
- **생태계 연동**: Handoff, AirDrop, Universal Clipboard, Sidecar와 같은 기능을 통해 다른 Apple 기기와의 끊김 없는 연속성을 제공합니다.
- **보안**: Gatekeeper, FileVault 암호화, 시스템 무결성 보호(SIP), 샌드박스화된 응용 프로그램 환경 등 강력한 내장 보안 기능.

### 5. 개발자를 위한 정보

- **Xcode**: Apple 플랫폼용 소프트웨어를 개발하기 위한 통합 개발 환경(IDE). 코드 편집기, 디버거, 인터페이스 빌더를 포함합니다.
- **Swift**: Apple이 개발한 현대적이고 빠르며 안전하고 상호작용적인 프로그래밍 언어.
- **Objective-C**: macOS 및 iOS 개발에 사용되던 레거시 객체 지향 언어.
- **터미널 & zsh**: Z 셸을 기본으로 하는 강력한 명령줄 인터페이스.
- **Homebrew**: Apple에서 제공하지 않는 명령줄 도구나 소프트웨어를 설치하기 위한 인기 있는 서드파티 패키지 관리자.
