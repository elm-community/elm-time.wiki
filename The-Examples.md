# elm-time Examples

This page covers knowledge conveyed in these two examples
and how to set up your system to build and run them.

## Feature Highlights

### For elm-time

* How to use **Elm flags** to retrieve an initial time from Javacript.
* The differences working with **utc-only** and **time zones**.

## Installation

### Prerequisites

| **Name** | **Version** | **Installation** |
|---|---|---|
| elm | \>=&nbsp;0.18.0 | **[Install](https://guide.elm-lang.org/install.html)** |
| node | v8.9.3 | **[node dist](https://nodejs.org/dist/v8.9.3/)** |
| npm | 5.5.1 | Included as part of **node** install above |
| elm-live | \>=&nbsp;v2.7.5 | `npm install -g elm-live` |

### Install and Run

1. `cd` into your Elm projects' folder
1. Perform the following commands:
    ```bash
    git clone git@github.com:elm-community/elm-time.git
    cd elm-time
    elm-make --warn
    cd examples/with-timezone   # or examples/without-timezone
    ```
1.  For **elm18** installations:
    ```bash
    elm-live --output=index.js Main.elm --open --warn
    ```
1.  For **elm19** installations:
    ```bash
    elm-live Main.elm --open -- --output=index.js
    ```
1. Browse http://localhost:8000 and observe the following browser screen for **with-timezone** example:  
![with_timezone](assets/with_timezone.png)  
Change to a different timezone in the dropdown and observe how the **ISO8601** rendering changes.
1. Browse http://localhost:8000 and observe the following browser screen for **without-timezone** example:  
![with_timezone](assets/without_timezone.png)
