<!--
HarbourNova
Copyright 2026 Eric Lendvai (WA-USA)
SPDX-License-Identifier: GPL-3.0-or-later
-->

# HN Web Foundation

*The browser components behind DataWharf, the HarbourNova Project Editor, debugger attachment, HN Central and the Local Sandbox.*

**Developer overview — December 19, 2026**

Open the HarbourNova Project Editor and select a field in its tree. In the Local Sandbox, select an example in the tree of installed examples. The two trees present different information. One identifies a location in a project document. The other identifies an example and its source. Both use `hnw-treeview`.

That reuse is the purpose of **HN Web Foundation (HNWF)**. It supplies browser-side Web Components, styles and utilities. It also enhances ordinary HTML forms and tables. A host supplies the data, decides which actions are valid and carries them out. The same browser component can participate in a page returned by a FastCGI application or in an editor panel using a local message channel.

The term *Web Foundation* identifies this specific layer. A complete web application may also need request handling, sessions, routing, database access and application services. Those responsibilities belong to the application and the wider web framework. A page using an HNWF field does not need an HN compiler in the browser.

## Where the components are already used

These examples come from the development versions of DataWharf and the HarbourNova extension. They describe actual integrations. The availability of a particular panel depends on the installed extension.

| Host | Components or facilities in use | Work performed by the host |
| --- | --- | --- |
| DataWharf | Text and password fields, form controllers, initial focus, time-zone capture, actions and table enhancement | Generates HTML, processes form actions and obtains application data. |
| HN Project Editor | Tree view, text area, dialog and action bar | Selects a document field, prepares an edit, reviews a difference and applies an approved change. |
| HN Attach | Text fields and action bar | Checks the local process, expected executable and retained build information before attaching the debugger. |
| HN Local Sandbox | Search fields, tag picker, separate example trees, checkboxes, dialogs, text areas and action bars | Resolves example identities, reads files, builds, executes and compares output. |
| HN Central | Checkboxes with the shared styling and browser runtime | Reads and changes the visibility of editor shortcuts at the selected settings scope. |

The API Explorer is accessible from Central and has its own implementation. Opening a tool through a common navigation panel does not imply that the tool itself is built with HNWF.

## A field from the debugger panel

The external-worker attachment panel asks for a local process identifier. It uses a text input with a numeric input hint and a maximum length. The panel also asks for the expected executable, the retained build receipt and the listener port. Each field has a different role even when the underlying input component is the same.

The following small page isolates the process field and action bar. It prints the submitted form value on the page. It never starts a process or attaches a debugger. Use it to check that the component upgrades, the form sees the current value and the button works with a keyboard.

Place `FieldCheck.html` beside an available HNWF `dist` directory and serve that folder with a local development web server. The paths below refer to the distribution files. They require no package registry lookup in the browser.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>HN Web Foundation field check</title>
  <link rel="stylesheet" href="./dist/hn-web.css">
</head>
<body>
  <form id="check" data-hnw-initial-focus="pid">
    <label for="pid">Local worker PID</label>
    <hnw-input-text id="pid" name="WorkerPid"
                    aria-label="Local worker PID"
                    inputmode="numeric" maxlength="10"
                    autocomplete="off"></hnw-input-text>
    <hnw-action-bar>
      <button type="submit">Read field</button>
      <button type="reset">Clear</button>
    </hnw-action-bar>
    <output id="result" aria-live="polite"></output>
  </form>

  <script type="module">
    import HNWeb from "./dist/hn-web.js"

    const form = document.querySelector("#check")
    const output = document.querySelector("#result")
    const fields = HNWeb.controllers.start({root: document, observe: true})

    form.addEventListener("submit", event => {
      event.preventDefault()
      const value = new FormData(form).get("WorkerPid")
      output.textContent = value === null ? "Field missing" : "Value = " + value
    })

    form.addEventListener("reset", () => {
      output.textContent = ""
    })

    await fields.ready
    form.dataset.ready = "true"
  </script>
</body>
</html>
```

Enter `1234` and choose **Read field**. The expected output is `Value = 1234`. Choose **Clear**, then **Read field** again. The value is now the empty string. A missing entry in the form data produces the distinct `Field missing` diagnostic.

There are several details worth retaining when adapting this pattern.

- `id` connects the field to the label and the initial-focus request. `name` supplies the form key. The server or form reader sees `WorkerPid`.
- The program reads `FormData` at submission time. The original HTML attribute need not contain the latest edit.
- The action bar contains ordinary buttons. Their explicit types distinguish an action that submits a form from one that resets it. A button performing only a local operation should normally have `type="button"`.
- `inputmode="numeric"` asks for an appropriate input experience. It cannot verify that a process exists or belongs to the expected build. The debugger host performs those checks.

## How a component becomes available

The package is called `@harbournova/hn-web-foundation`. Its browser entry exports the `HNWeb` namespace and registers the default elements. The stylesheet supplies common visual rules and the public CSS variables. An optional SVG sprite supplies icons. The JavaScript and CSS can be hosted by the consuming application.

| Package entry | Purpose |
| --- | --- |
| `@harbournova/hn-web-foundation` | Combined production JavaScript module |
| `@harbournova/hn-web-foundation/split` | Development entry using the individual source modules |
| `@harbournova/hn-web-foundation/styles.css` | Common stylesheet |
| `@harbournova/hn-web-foundation/icons.svg` | Optional SVG symbols |

A package name in an import requires a resolver. In a browser, the host can supply an import map. The field check uses a relative module URL so it can run directly from a served distribution. The two approaches reach the same public interface. The combined and split distributions are alternative ways of loading a coherent build. Loading both to get one extra component makes diagnostics harder.

In the browser console, check the registration independently of the host application.

```js
const field = document.querySelector("#pid")
console.log(customElements.get("hnw-input-text"))
console.log(field.value)
console.log(new FormData(field.form).get("WorkerPid"))
```

An undefined registration points to module loading or initialization. A correct field value and an absent form entry point to the form owner, the field's name, a disabled state or the submission path. A correct form entry and an incorrect application result call for inspection of the receiving code.

## What the component families do

| Family | Examples | Integration detail |
| --- | --- | --- |
| Editing | `hnw-input-text`, `hnw-input-password`, `hnw-textarea` | Read the current value. Preserve labels, focus, validation and reset behavior. |
| Numeric and calendar input | `hnw-input-integer`, `hnw-input-number`, `hnw-input-date`, `hnw-input-datetime-local` | Convert submitted representations under the receiving datatype contract. A local date-time input has no UTC offset. |
| Choosing values | `hnw-select`, `hnw-combobox`, `hnw-tag-picker` | Separate the stored value from its visible label. Test keyboard navigation and an empty selection. |
| Independent and grouped switches | `hnw-checkbox`, `hnw-radio` | Use current checked state and listen for change. |
| Navigation and ordering | `hnw-treeview`, `hnw-reorder-list` | Preserve item identity when the display order changes. |
| Dialogs and actions | `hnw-dialog`, `hnw-action`, `hnw-action-bar` | Decide who owns confirmation, cancellation and any pending changes. |

Applications can combine these elements with ordinary HTML. For example, the Sandbox uses a native `select` for source selection and an HNWF tag picker for the multi-value filter. A host can adopt one component at a time and keep its existing form and submission contract.

## DataWharf and the life of a page

DataWharf is a working example of a server application consuming the shared browser package. Its Harbour source assembles the page header and selects the correct static assets. An import map resolves the package to a local distribution. In development the individual modules can be inspected separately. The combined distribution provides a single JavaScript entry for normal use.

The page supplies the application vocabulary. `data-hnw-initial-focus` identifies the initial control, `data-hnw-browser-time-zone` marks the field receiving the browser's zone, and `data-hnw-form-action` identifies an action. DataWharf's runtime connects this last convention to its form field named `ActionOnSubmit`.

The essential startup sequence is small.

```js
import HNWeb from "@harbournova/hn-web-foundation"

const root = document
const fields = HNWeb.controllers.start({
  root,
  observe: true,
  formActionFieldName: "ActionOnSubmit"
})
const grids = HNWeb.grid.start({root, observe: true})

await Promise.all([fields.ready, grids.ready])
```

The import here assumes the same kind of mapping or a package-aware build. Registration makes the custom elements known to the browser. The controllers initialize behaviors described by attributes on the host page. The grid controller manages eligible tables. Waiting for both readiness promises lets subsequent code depend on their initial pass.

### Updating part of a page

An application that replaces a region can preserve the surrounding page and reinitialize just the new content. With observation enabled, inserted nodes are detected under the selected root. DataWharf also offers a deliberate refresh path. For a known replacement region the relevant operations are these.

```js
await fields.refresh(region)
HNWeb.grid.refreshAll(region)
```

When the host permanently replaces the managed root, disconnect the controllers associated with it.

```js
fields.disconnect()
grids.disconnect()
```

Keep the handles with the code that owns the root. DataWharf reuses its active handles when asked to start again on the same root. On a root change it disconnects the previous installation. This matters for actions. One button press should still result in one action after repeated partial page updates.

The table enhancer works on ordinary HTML tables. It can recognize normal links, links intended for another browsing context, default row actions and sticky regions. A native link, a text selection and an interactive field within a row have their own behavior. Check those targets separately from the remaining clickable row area.

## Inside VS Code and VSCodium

A webview is a browser surface embedded in the editor. The extension packages its Foundation assets locally and constructs URLs appropriate to that surface. The extension and the webview communicate by messages. An HTML control has no independent knowledge of an HN workspace or a project's build rules.

### Project Editor

The document tree identifies fields. The editor offers field controls and a JSON representation. A proposed change can be shown as a difference before the developer applies it. HNWF supplies the tree, text area, dialogs and action layout. The extension interprets project paths, checks the document and owns the operation that changes it.

### Sandbox

The tree identifies a particular example and its source. The tag picker edits or filters the local selection. The host resolves the stable identity again before running anything. A title alone is insufficient because a personal copy can have the same visible title as the original. The example files, selected toolset, comparison policy and resulting execution all live outside the generic tree component.

### Central

Central constructs an `hnw-checkbox` for each configurable shortcut. On change it reads `checked` and sends the setting identifier, selected scope and Boolean value to the host. The host applies the preference and sends back effective state. A workspace override can explain why changing a user preference has no visible effect in the current workspace.

This division allows the same UI library to serve very different applications. A new way of navigating a tree can benefit several hosts. A rule governing when an HN project can be saved belongs with the Project Editor.

## Styling, deployment and practical checks

Default elements use the `hnw-` prefix. Declarative behaviors use `data-hnw-` attributes. Public CSS custom properties begin with `--hnw-`. The host can supply spacing, type and theme values without reaching into a component's private DOM. Keep application-specific selectors in the host stylesheet. A browser page can follow its own theme preference while an editor panel follows the active editor theme.

Ship related JavaScript, CSS and any referenced icons together. The production module has a source map for tracing combined code back to individual source modules. A missing icon and an unregistered element are separate failures. A sprite can be absent even when the field is fully functional.

Before replacing a package used by several screens, check a small set of observable interactions.

| Test | Expected observation |
| --- | --- |
| Edit, submit and reset the field check | The form returns the edited value and then the reset value. |
| Navigate a tree with the keyboard | Focus and selection remain distinguishable. Activation reaches the intended item. |
| Refresh a region twice | An action fires once. A new field participates in its form. |
| Open and close a dialog | Focus returns to a useful location. Content remains accessible in a narrow host. |
| Change theme and zoom | Labels, disabled controls, focused controls and feedback remain readable. |
| Open the installed editor panels offline | Packaged controls still load. A separate request for current news may require a connection. |

The integration test that counts is the operation the user intended. A visible button, a registered element and a completed host action are three separate observations.

## Related reading

[HN Central and the Local Sandbox](HarbourNova_Central_and_the_Local_Sandbox.md) · [Build toolset and editors](HarbourNova_Build_Toolset_Developer_Overview.md) · [Text and binary data](HarbourNova_Text_Unicode_and_Binary_Data.md) · [JSON](HarbourNova_Json_Data_Type.md)
