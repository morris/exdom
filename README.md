# exdom

Essential DOM utilities.

- Query selector shortcuts
- Soft HTML, text, attribute, and input value setters
- Reconciliation
- Type-safe DOM event management

Inspired by learnings from
[VANILLA TODO](https://github.com/morris/vanilla-todo), a case study on viable
techniques for vanilla web development.

## Installation

Via npm:

```sh
npm install exdom
```

When not using a bundler, exdom can be imported via CDN:

```ts
// src/exdom.js or src/exdom.ts
export * from 'https://cdn.jsdelivr.net/npm/exdom@2/dist/exdom.min.js';

// src/exdom.d.ts
declare module 'https://cdn.jsdelivr.net/npm/exdom@2/dist/exdom.min.js' {
  export * from 'exdom';
}

// src/app.js or src/app.ts
import { ... } from './exdom.js';

// ...
```

## Usage

A very basic to-do app with exdom could look like this (in TypeScript, but
JavaScript is equally possible) and covers most of exdom's
[functions](https://morris.github.io/exdom):

```ts
import {
  CustomEventElement,
  qsr,
  reconcile,
  requestAnimationFrameOnce,
  setText,
  setValue,
  TypedCustomEvent,
} from 'exdom';

// Type-safe custom DOM event details

interface TodoAppEvents {
  addTodoItem: string;
  toggleTodoItem: string;
  todoItem: TodoItemData;
}

interface TodoItemData {
  id: string;
  label: string;
  done: boolean;
}

// Component functions

function TodoApp(el: CustomEventElement<TodoAppEvents>) {
  // Base HTML

  el.innerHTML = /* html */ `
    <h1>To-Do</h1>
    <p>
      <input type="text" name="label">
      <button type="button" class="add">Add</button>
    </p>
    <ul class="items"></ul>
  `;

  // Initial data

  let items: TodoItemData[] = [
    {
      id: crypto.randomUUID(),
      label: 'Hello, world!',
      done: false,
    },
  ];

  // Idempotent update

  function update() {
    // Reconcile todo item components with item list
    reconcile({
      container: qsr(el, '.items'),
      items,
      create: () => TodoItem(document.createElement('li')),
      update: (el, item) =>
        el.dispatchEvent(new TypedCustomEvent('todoItem', { detail: item })),
    });
  }

  // Action handlers

  el.addEventListener('addTodoItem', (e) => {
    const newItem = {
      id: crypto.randomUUID(),
      label: e.detail,
      done: false,
    };

    items = [...items, newItem];

    requestAnimationFrameOnce(update);
  });

  el.addEventListener('toggleTodoItem', (e) => {
    items = items.map((item) =>
      item.id === e.detail ? { ...item, done: !item.done } : item,
    );

    requestAnimationFrameOnce(update);
  });

  // UI Events

  const labelInput = qsr<HTMLInputElement>(el, '[name=label]');

  qsr(el, '.add').addEventListener('click', () => {
    el.dispatchEvent(
      new TypedCustomEvent('addTodoItem', {
        detail: labelInput.value,
        bubbles: true,
      }),
    );
    setValue(labelInput, '');
  });

  update(); // Initial update

  return el;
}

function TodoItem(el: CustomEventElement<TodoAppEvents>) {
  el.innerHTML = /* html */ `
    <input type="checkbox">
    <label></label>
  `;

  let data: TodoItemData;

  function update() {
    setText(qsr(el, 'label'), data.label);
    setValue(qsr(el, '[type=checkbox]'), data.done);
  }

  el.addEventListener('todoItem', (e) => {
    data = e.detail;
    requestAnimationFrameOnce(update);
  });

  qsr(el, '[type=checkbox]').addEventListener('click', () => {
    el.dispatchEvent(
      new TypedCustomEvent('toggleTodoItem', {
        detail: data.id,
        bubbles: true,
      }),
    );
  });

  return el;
}

// Mount to document

TodoApp(qsr(document, '#app'));
```

## API Reference

```ts
/**
 * Shortcut for `querySelector` with `:scope` prefix.
 */
export function qs<T extends Element = HTMLElement>(
  scope: ParentNode,
  selectors: string,
);

/**
 * Shortcut for `querySelectorAll` with `:scope` prefix.
 */
export function qsa<T extends Element = HTMLElement>(
  scope: ParentNode,
  selectors: string,
);

/**
 * Shortcut for `querySelector` with `:scope` prefix.
 * Throws if no matching element is found.
 */
export function qsr<T extends Element = HTMLElement>(
  scope: ParentNode,
  selectors: string,
);

/**
 * Maps given data items to DOM elements and reconciles the result with the
 * existing elements in the given container.
 */
export function reconcile<TItem, TChild extends HTMLElement>(
  options: {
    /**
     * Target container
     */
    container: HTMLElement;
    /**
     * List of data items
     */
    items: TItem[];
    /**
     * Key function for item identification.
     * If omitted, `item.id` or `item.key` or `item` (if a string) or `index` is used.
     */
    key?: (item: TItem, index: number) => string;
    /**
     * Function that creates an element from a given data item
     */
    create: (item: TItem, index: number) => TChild;
    /**
     * Function that updates an existing element using the given data item
     */
    update?: (child: TChild, item: TItem, index: number) => void;
  },
)

/**
 * Request the given callback to be called exactly once in the next animation
 * frame.
 */
export function requestAnimationFrameOnce(callback: () => void);

/**
 * Sets one or more attributes softly, i.e. does not make any changes if the
 * attribute already has the provided value. Removes the attribute if the
 * provided value is `false` or `undefined` or `null`. Sets the attribute to
 * the empty string if the provided value is `true`.
 */
export function setAttr(
  el: HTMLElement,
  name: string | Record<string, string | number | boolean | null | undefined>,
  value?: string | number | boolean | null | undefined,
);

/**
 * Sets inner HTML softly, i.e. without changing anything if the inner HTML
 * already matches the given HTML.
 */
export function setHTML(el: HTMLElement, html: string);

/**
 * Sets inner text softly, i.e. without changing anything if the inner text
 * already matches the given text.
 */
export function setText(el: HTMLElement, text: string);

/**
 * Sets the value of an input, select, or textarea softly, i.e. without changing
 * anything if the current input value already matches the given value.
 */
export function setValue(el: HTMLElement, value: unknown);

/**
 * Escapes HTML in the given text.
 */
export function escapeHTML(text: string);

/**
 * Type-safe event listener and dispatch signatures for the custom events
 * defined in `TDetails`.
 */
export type CustomEventTarget<TDetails>;

/**
 * Extends an element type with type-safe event listener signatures for the
 * custom events defined in `TDetails`.
 */
export type CustomEventElement<
  TDetails,
  TElement = HTMLElement,
>;

/**
 * Typed custom event (technically a typed alias of `CustomEvent`).
 * Use with `CustomEventTarget.dispatchEvent` to infer `detail` types
 * automatically.
 */
export const TypedCustomEvent;
```

## Tests

- `npx playwright install` (once)
- `npm test`
