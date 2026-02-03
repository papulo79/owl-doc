# AGENTS.md

This is a **documentation-only repository** containing HTML documentation for OWL (Odoo Web Library). There are no build scripts, tests, or linting configured.

## Repository Structure

- Contains only HTML documentation files (`.html`)
- No package.json, pyproject.toml, or build tools
- Source of truth for OWL coding conventions in Spanish

## OWL Code Style Guidelines

Based on the documentation examples:

### Module Declaration
```javascript
/** @odoo-module */
import { Component, useState } from "@odoo/owl";
```
Always start OWL module files with `/** @odoo-module */` comment.

### Imports
```javascript
import { Component, useState, onMounted, useRef } from "@odoo/owl";
import { registry } from "@web/core/registry";
import { useService } from "@web/core/utils/hooks";
import { useBus } from "@web/core/utils/hooks";
```

### Component Structure
```javascript
export class MyComponent extends Component {
    static template = "my_module.MyComponent";
    
    static props = {
        title: String,
        count: { type: Number, optional: true },
        onAction: { type: Function, optional: true },
    };
    
    setup() {
        // All hooks must be called in setup()
        this.state = useState({ value: 0 });
        this.orm = useService("orm");
        this.notification = useService("notification");
    }
    
    myMethod() {
        this.state.value++;
    }
}
```

### Props Definition
- Use `static props = {}` to define props
- Types: `String`, `Number`, `Boolean`, `Array`, `Object`, `Function`
- Add `optional: true` for non-required props
- Callbacks should be typed as `Function` with `optional: true`

### State Management
```javascript
setup() {
    this.state = useState({
        data: [],
        loading: true,
        error: null,
    });
}

// Modify state directly (reactive)
this.state.data.push newItem);
this.state.loading = false;
```
- NEVER reassign entire state: `this.state = newState` (breaks reactivity)
- Only modify properties wrapped in `useState()`
- Use computed getters for derived data

### Hooks Usage
**MUST be called in `setup()` only:**
```javascript
setup() {
    this.state = useState({ value: 0 });
    onMounted(() => console.log('mounted'));
    onWillUnmount(() => cleanup());
    this.inputRef = useRef('myInput');
    this.orm = useService("orm");
    useBus(this.env.bus, 'event', handler);
}
```

### Naming Conventions
- **Components**: PascalCase (`DashboardWidget`, `TodoList`)
- **Methods**: camelCase (`loadData`, `handleSubmit`)
- **State properties**: camelCase (`isLoading`, `hasError`)
- **Props**: camelCase matching method parameters
- **Template files**: snake_case (`my_module.xml`)
- **Service names**: lowercase (`"orm"`, `"action"`, `"dialog"`)

### Templates (QWeb)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<templates xml:space="preserve">
    <t t-name="my_module.MyComponent">
        <div class="component">
            <h3 t-esc="props.title"/>
            <p t-if="state.loading">Loading...</p>
            <ul t-foreach="state.items" t-as="item" t-key="item.id">
                <li t-esc="item.name"/>
            </ul>
        </div>
    </t>
</templates>
```
- Always include `t-key` in `t-foreach` for performance
- Use `t-esc` for escaped text (safe)
- Use `t-out` for HTML (rare, use carefully)
- Events: `t-on-click`, `t-on-change`, etc.

### Computed Getters
```javascript
get filteredItems() {
    return this.state.items.filter(item => item.active);
}

get totalCount() {
    return this.state.items.length;
}
```
Use getters for derived data that depends on state/props.

### Error Handling
```javascript
async loadData() {
    this.state.loading = true;
    this.state.error = null;
    
    try {
        const result = await this.orm.searchRead('res.partner', [], ['name']);
        this.state.data = result;
    } catch (error) {
        this.state.error = error.message;
        this.notification.add('Error loading data', { type: 'danger' });
    } finally {
        this.state.loading = false;
    }
}
```

### Common Odoo Services
```javascript
this.orm = useService("orm");         // Database operations
this.action = useService("action");     // Execute actions
this.dialog = useService("dialog");    // Show modals
this.notification = useService("notification");  // Toasts
this.router = useService("router");     // Navigation
this.http = useService("http");         // HTTP requests
```

### Registry Pattern
```javascript
import { registry } from "@web/core/registry";

export class MyWidget extends Component {
    // ...
}

registry.category("web.widgets").add("MyWidget", MyWidget);
```

## When Working with This Repository

- This repository contains **documentation only**
- There are no tests to run
- There are no build commands
- When updating HTML docs, maintain the existing CSS styling
- Keep examples consistent with OWL conventions shown above
- Ensure code examples are syntactically correct
- Use Spanish language for documentation text
