# Loop Node Specification

## Overview

The Loop Node is a container-type workflow node that executes a sub-graph multiple times with configurable iteration variables and break conditions. It supports accumulating outputs across iterations, tracking LLM usage, and conditional exits.

**Node Type**: `loop`
**Classification**: Logic
**Execution Type**: Container (contains sub-graph)
**Version**: 1

---

## Core Concepts

1. **Container Pattern**: The loop node contains child nodes forming a sub-graph
2. **Iteration Execution**: Each iteration creates an isolated execution context
3. **Variable Persistence**: Loop variables persist and update across iterations
4. **Conditional Exit**: Break conditions evaluated before and during loop
5. **Output Accumulation**: Special handling for aggregating iteration results

---

## Data Structures

### LoopNodeType

```typescript
interface LoopNodeType {
  // Node identification
  id: string
  type: 'loop'

  // Loop structure
  start_node_id: string           // ID of loop-start marker node
  loop_id?: string                // Marked on all child nodes
  _children?: string[]            // IDs of child nodes

  // Loop control
  loop_count: number              // Maximum iterations (1 to MAX_COUNT)
  logical_operator: LogicalOperator  // 'and' | 'or'
  break_conditions: Condition[]   // Exit conditions
  error_handle_mode: ErrorHandleMode

  // Loop variables
  loop_variables?: LoopVariable[]

  // Visual/UI
  width?: number
  height?: number
  position: { x: number, y: number }
  selected?: boolean
}
```

### LoopVariable

```typescript
interface LoopVariable {
  id: string                      // Unique identifier
  label: string                   // Variable name (used in selectors)
  var_type: VarType              // Data type
  value_type: 'constant' | 'variable'  // Source type
  value: any                      // Initial value
}
```

**Supported VarType values**:
- `string`, `number`, `boolean`, `object`
- `array[string]`, `array[number]`, `array[boolean]`, `array[object]`, `array[file]`

**Value Type Behavior**:
- `constant`: Direct value (string, number, boolean, object literal)
- `variable`: Variable selector array `[node_id, variable_name]`

### Condition

```typescript
interface Condition {
  id: string
  variable_selector: string[]     // [node_id, variable_name]
  comparison_operator: ComparisonOperator
  value: any                      // Comparison value (optional for some operators)
  varType: VarType               // Type of variable being compared
  sub_variable_condition?: SubVariableCondition  // For object types
}

interface SubVariableCondition {
  logical_operator: LogicalOperator
  conditions: Condition[]         // Nested conditions for object properties
}
```

### ComparisonOperator

Type-specific operators:

**String**: `contains`, `notContains`, `startWith`, `endWith`, `is`, `isNot`, `empty`, `notEmpty`

**Number**: `=`, `≠`, `>`, `<`, `≥`, `≤`, `empty`, `notEmpty`

**Boolean**: `is`, `isNot`, `empty`, `notEmpty`

**Object**: `empty`, `notEmpty`

**Array**: `contains`, `notContains`, `empty`, `notEmpty`

**File**: `exists`, `notExists`

### LogicalOperator

```typescript
enum LogicalOperator {
  and = 'and',
  or = 'or'
}
```

---

## Configuration Schema

### Minimal Configuration

```json
{
  "id": "loop_1234",
  "type": "loop",
  "start_node_id": "loop_start_5678",
  "loop_count": 10,
  "logical_operator": "and",
  "break_conditions": [],
  "loop_variables": [],
  "_children": ["loop_start_5678"]
}
```

### Full Configuration Example

```json
{
  "id": "loop_1234",
  "type": "loop",
  "start_node_id": "loop_start_5678",
  "loop_count": 10,
  "logical_operator": "and",
  "break_conditions": [
    {
      "id": "cond_001",
      "variable_selector": ["loop_1234", "counter"],
      "comparison_operator": ">=",
      "value": "5",
      "varType": "number"
    },
    {
      "id": "cond_002",
      "variable_selector": ["llm_node_1", "output"],
      "comparison_operator": "contains",
      "value": "STOP",
      "varType": "string"
    }
  ],
  "loop_variables": [
    {
      "id": "var_001",
      "label": "counter",
      "var_type": "number",
      "value_type": "constant",
      "value": 0
    },
    {
      "id": "var_002",
      "label": "items",
      "var_type": "array[string]",
      "value_type": "variable",
      "value": ["input_node", "item_list"]
    }
  ],
  "_children": ["loop_start_5678", "llm_node_1", "tool_node_1"],
  "error_handle_mode": "terminated",
  "position": { "x": 100, "y": 200 },
  "width": 800,
  "height": 600
}
```

---

## Execution Behavior

### Execution Flow

```
1. INITIALIZATION
   ├─ Extract loop_count, break_conditions, loop_variables
   ├─ Initialize loop variables in variable pool
   └─ Create condition processor

2. PRE-LOOP CONDITION CHECK
   ├─ Evaluate break_conditions with logical_operator
   └─ If true → skip loop (effective loop_count = 0)

3. ITERATION LOOP (for i = 0 to loop_count - 1)
   ├─ Clear variables from previous iteration
   ├─ Create isolated sub-graph execution context
   ├─ Execute sub-graph starting from start_node_id
   ├─ Collect outputs and accumulate
   ├─ Update loop variables
   ├─ Check break_conditions
   └─ If break → exit loop early

4. FINALIZATION
   ├─ Aggregate LLM usage across iterations
   ├─ Compile final outputs
   └─ Emit completion event with metadata
```

### Variable Scoping

**Loop Variables**:
- Accessible within loop via: `{{#loop_node_id.variable_name#}}`
- Persist across iterations
- Updated after each iteration

**Child Node Outputs**:
- Accessible only within same iteration
- Cleared between iterations
- Prevents stale data issues

**External Variables**:
- Read-only access to variables from outside loop
- Standard selector syntax: `{{#node_id.variable_name#}}`

### Break Condition Evaluation

**Timing**:
1. Before loop starts (if true, skip entire loop)
2. After each iteration (if true, exit early)

**Logic**:
```python
# AND: All conditions must be true
logical_operator = "and" → condition_1 AND condition_2 AND ...

# OR: Any condition must be true
logical_operator = "or" → condition_1 OR condition_2 OR ...
```

**Nested Conditions** (for object types):
```json
{
  "variable_selector": ["node_1", "user_object"],
  "varType": "object",
  "sub_variable_condition": {
    "logical_operator": "and",
    "conditions": [
      {
        "variable_selector": ["node_1", "user_object.age"],
        "comparison_operator": ">",
        "value": "18"
      },
      {
        "variable_selector": ["node_1", "user_object.status"],
        "comparison_operator": "is",
        "value": "active"
      }
    ]
  }
}
```

### Output Accumulation

**Special Handling for "answer" Output**:
```python
# Concatenated with newlines across iterations
final_answer = iteration_1_answer + "\n" + iteration_2_answer + "\n" + ...
```

**Other Outputs**:
```python
# Last iteration wins (overwritten)
final_output = last_iteration_output
```

**Per-Iteration Storage**:
All loop variable values stored in metadata:
```json
{
  "LOOP_VARIABLE_MAP": {
    "0": { "counter": 0, "sum": 0 },
    "1": { "counter": 1, "sum": 1 },
    "2": { "counter": 2, "sum": 3 }
  }
}
```

---

## Input/Output Schema

### Inputs

```typescript
interface LoopNodeInputs {
  loop_count: number
  [variable_name: string]: any   // One entry per loop variable
}
```

Example:
```json
{
  "loop_count": 10,
  "counter": 0,
  "items": ["apple", "banana", "cherry"]
}
```

### Outputs

```typescript
interface LoopNodeOutputs {
  answer?: string                // Concatenated if present
  [output_name: string]: any     // Other outputs from last iteration
}
```

Example:
```json
{
  "answer": "Result 1\nResult 2\nResult 3",
  "final_count": 3,
  "last_item": "cherry"
}
```

### Metadata

```typescript
interface LoopNodeMetadata {
  TOTAL_TOKENS: number           // Sum across all iterations
  TOTAL_PRICE: number            // Sum across all iterations
  CURRENCY: string               // e.g., "USD"
  COMPLETED_REASON: 'loop_completed' | 'loop_break'
  LOOP_DURATION_MAP: {
    [iteration_index: string]: number  // Seconds per iteration
  }
  LOOP_VARIABLE_MAP: {
    [iteration_index: string]: Record<string, any>  // Variable values per iteration
  }
}
```

Example:
```json
{
  "TOTAL_TOKENS": 1500,
  "TOTAL_PRICE": 0.045,
  "CURRENCY": "USD",
  "COMPLETED_REASON": "loop_break",
  "LOOP_DURATION_MAP": {
    "0": 1.234,
    "1": 1.456,
    "2": 1.389
  },
  "LOOP_VARIABLE_MAP": {
    "0": { "counter": 0, "sum": 0 },
    "1": { "counter": 1, "sum": 1 },
    "2": { "counter": 2, "sum": 3 }
  }
}
```

---

## Events & Lifecycle

### Event Types

#### 1. LoopStartedEvent
```typescript
interface LoopStartedEvent {
  type: 'loop-started'
  node_id: string
  start_at: string               // ISO timestamp
  inputs: Record<string, any>
  metadata: Record<string, any>
}
```

#### 2. LoopNextEvent
```typescript
interface LoopNextEvent {
  type: 'loop-next'
  node_id: string
  index: number                  // Next iteration index
  pre_loop_output: any          // Outputs from previous iteration
}
```

#### 3. LoopSucceededEvent
```typescript
interface LoopSucceededEvent {
  type: 'loop-succeeded'
  node_id: string
  start_at: string
  inputs: Record<string, any>
  outputs: Record<string, any>
  metadata: LoopNodeMetadata
  steps: number                  // Total iterations executed
}
```

#### 4. LoopFailedEvent
```typescript
interface LoopFailedEvent {
  type: 'loop-failed'
  node_id: string
  start_at: string
  inputs: Record<string, any>
  outputs: Record<string, any>  // Partial outputs
  metadata: Record<string, any>
  steps: number                  // Iterations before failure
  error: string
}
```

### Event Flow Example

```
1. LoopStartedEvent (index: -, steps: 0)
2. [Sub-graph events for iteration 0]
3. LoopNextEvent (index: 1)
4. [Sub-graph events for iteration 1]
5. LoopNextEvent (index: 2)
6. [Sub-graph events for iteration 2]
7. LoopSucceededEvent (steps: 3)
```

---

## UI/UX Requirements

### Visual Representation

**Container Appearance**:
- Rounded rectangle with dotted border
- Background grid pattern (optional)
- Semi-transparent fill
- Title badge: "Loop" with iteration count indicator

**Auto-sizing**:
- Container expands to fit all child nodes
- Minimum padding: 40px around children
- Dynamically adjusts on child node movement

**Child Node Constraints**:
- Child nodes must stay within loop boundaries
- Drag operations constrained to loop area
- Visual feedback when approaching boundaries

**Placeholder States**:
1. **Empty Loop**: Show "Add a loop start block" placeholder
2. **Only Loop-Start**: Show "Add blocks here" prompt

### Configuration Panel

**Sections**:

1. **Loop Variables**
   - Add/Remove variable buttons
   - Per-variable configuration:
     - Label (text input, required)
     - Type (dropdown: string, number, object, array types)
     - Value Type (toggle: constant vs. variable)
     - Value (input based on type, or variable selector)
   - Validation: Label must be non-empty and unique

2. **Break Conditions**
   - Add/Remove condition buttons
   - Logical operator toggle (AND/OR) - shown when multiple conditions
   - Per-condition configuration:
     - Variable selector (multi-level dropdown)
     - Comparison operator (dropdown based on variable type)
     - Value input (shown for operators that require value)
     - Sub-conditions (for object types)
   - Validation: Variable, operator, and value (if required) must be set

3. **Loop Count**
   - Slider (1 to MAX_COUNT, default: 10)
   - Numeric input (synced with slider)
   - Validation: Must be >= 1 and <= MAX_COUNT

**Interaction Patterns**:
- Real-time validation with inline error messages
- Disabled "Add" buttons when invalid state
- Confirmation dialog when removing variables/conditions
- Variable selector shows only valid upstream variables

### Execution Visualization

**During Execution**:
- Show current iteration index (e.g., "Iteration 2/10")
- Progress indicator (iteration / loop_count)
- Highlight currently executing child node
- Show iteration metrics: duration, tokens used

**Execution Log**:
- Collapsible iteration groups
- Per-iteration outputs preview
- Break condition status (when triggered)
- Duration and cost metrics per iteration

**Completion Status**:
- Success badge with total iterations
- Break condition badge (if exited early)
- Aggregated metrics: total duration, tokens, cost

---

## Validation Rules

### Configuration Validation

```typescript
function validateLoopNode(node: LoopNodeType): ValidationResult {
  const errors: string[] = []

  // Loop count
  if (node.loop_count < 1 || node.loop_count > MAX_COUNT) {
    errors.push(`Loop count must be between 1 and ${MAX_COUNT}`)
  }

  // Loop variables
  node.loop_variables?.forEach((variable, index) => {
    if (!variable.label || variable.label.trim() === '') {
      errors.push(`Loop variable ${index + 1}: Label is required`)
    }

    // Check for duplicate labels
    const duplicates = node.loop_variables.filter(v => v.label === variable.label)
    if (duplicates.length > 1) {
      errors.push(`Loop variable "${variable.label}" is duplicated`)
    }

    if (variable.value_type === 'constant' && variable.value === undefined) {
      errors.push(`Loop variable "${variable.label}": Value is required`)
    }

    if (variable.value_type === 'variable' && (!Array.isArray(variable.value) || variable.value.length === 0)) {
      errors.push(`Loop variable "${variable.label}": Variable selector is required`)
    }
  })

  // Break conditions
  node.break_conditions?.forEach((condition, index) => {
    if (!condition.variable_selector || condition.variable_selector.length === 0) {
      errors.push(`Break condition ${index + 1}: Variable is required`)
    }

    if (!condition.comparison_operator) {
      errors.push(`Break condition ${index + 1}: Comparison operator is required`)
    }

    // Check if value is required for this operator
    const operatorsWithoutValue = ['empty', 'notEmpty', 'exists', 'notExists']
    if (!operatorsWithoutValue.includes(condition.comparison_operator)) {
      if (condition.value === undefined || condition.value === '') {
        errors.push(`Break condition ${index + 1}: Value is required for operator "${condition.comparison_operator}"`)
      }
    }
  })

  // Start node
  if (!node.start_node_id) {
    errors.push('Loop must have a start node')
  }

  return {
    isValid: errors.length === 0,
    errors
  }
}
```

### Runtime Validation

**Before Execution**:
- All loop variables must have resolved values
- Break conditions must reference valid variables
- Sub-graph must be valid (no cycles, valid connections)

**During Execution**:
- Type coercion for comparison values
- Safe evaluation of conditions (ignore errors, treat as false)
- Graceful handling of missing variables

---

## Implementation Notes

### State Management (Vue)

```typescript
// Composable for loop node configuration
export function useLoopNodeConfig(nodeId: string) {
  const node = ref<LoopNodeType>()

  const addLoopVariable = (variable: LoopVariable) => {
    node.value.loop_variables.push(variable)
  }

  const removeLoopVariable = (variableId: string) => {
    node.value.loop_variables = node.value.loop_variables.filter(
      v => v.id !== variableId
    )
  }

  const updateLoopVariable = (variableId: string, updates: Partial<LoopVariable>) => {
    const index = node.value.loop_variables.findIndex(v => v.id === variableId)
    if (index !== -1) {
      node.value.loop_variables[index] = {
        ...node.value.loop_variables[index],
        ...updates
      }
    }
  }

  const addBreakCondition = (condition: Condition) => {
    node.value.break_conditions.push(condition)
  }

  const removeBreakCondition = (conditionId: string) => {
    node.value.break_conditions = node.value.break_conditions.filter(
      c => c.id !== conditionId
    )
  }

  const updateBreakCondition = (conditionId: string, updates: Partial<Condition>) => {
    const index = node.value.break_conditions.findIndex(c => c.id === conditionId)
    if (index !== -1) {
      node.value.break_conditions[index] = {
        ...node.value.break_conditions[index],
        ...updates
      }
    }
  }

  const toggleLogicalOperator = () => {
    node.value.logical_operator = node.value.logical_operator === 'and' ? 'or' : 'and'
  }

  const updateLoopCount = (count: number) => {
    node.value.loop_count = Math.max(1, Math.min(count, MAX_COUNT))
  }

  return {
    node,
    addLoopVariable,
    removeLoopVariable,
    updateLoopVariable,
    addBreakCondition,
    removeBreakCondition,
    updateBreakCondition,
    toggleLogicalOperator,
    updateLoopCount
  }
}
```

### Container Resize Logic

```typescript
export function useLoopNodeResize(nodeId: string) {
  const updateLoopNodeSize = (childNodes: Node[]) => {
    if (childNodes.length === 0) return

    let minX = Infinity
    let minY = Infinity
    let maxX = -Infinity
    let maxY = -Infinity

    childNodes.forEach(child => {
      minX = Math.min(minX, child.position.x)
      minY = Math.min(minY, child.position.y)
      maxX = Math.max(maxX, child.position.x + (child.width || 0))
      maxY = Math.max(maxY, child.position.y + (child.height || 0))
    })

    const PADDING = 40
    const width = maxX - minX + PADDING * 2
    const height = maxY - minY + PADDING * 2

    updateNode(nodeId, { width, height })
  }

  return { updateLoopNodeSize }
}
```

### Drag Constraint

```typescript
export function useLoopDragConstraint(loopNodeId: string) {
  const constrainChildPosition = (
    childNode: Node,
    newPosition: { x: number, y: number }
  ): { x: number, y: number } => {
    const loopNode = getNode(loopNodeId)
    const PADDING = 20

    const maxX = loopNode.width - childNode.width - PADDING
    const maxY = loopNode.height - childNode.height - PADDING

    return {
      x: Math.max(PADDING, Math.min(newPosition.x, maxX)),
      y: Math.max(PADDING, Math.min(newPosition.y, maxY))
    }
  }

  return { constrainChildPosition }
}
```

### Event Handling

```typescript
// Listen for loop execution events
export function useLoopExecutionEvents(nodeId: string) {
  const currentIteration = ref(0)
  const totalIterations = ref(0)
  const iterationOutputs = ref<Record<string, any>[]>([])
  const status = ref<'idle' | 'running' | 'completed' | 'failed'>('idle')

  onMounted(() => {
    eventBus.on('loop-started', (event) => {
      if (event.node_id === nodeId) {
        status.value = 'running'
        currentIteration.value = 0
        iterationOutputs.value = []
      }
    })

    eventBus.on('loop-next', (event) => {
      if (event.node_id === nodeId) {
        currentIteration.value = event.index
        iterationOutputs.value.push(event.pre_loop_output)
      }
    })

    eventBus.on('loop-succeeded', (event) => {
      if (event.node_id === nodeId) {
        status.value = 'completed'
        totalIterations.value = event.steps
      }
    })

    eventBus.on('loop-failed', (event) => {
      if (event.node_id === nodeId) {
        status.value = 'failed'
        totalIterations.value = event.steps
      }
    })
  })

  return {
    currentIteration,
    totalIterations,
    iterationOutputs,
    status
  }
}
```

---

## Constants

```typescript
// Maximum loop iterations
export const LOOP_NODE_MAX_COUNT = 1000

// Default configuration
export const DEFAULT_LOOP_COUNT = 10
export const DEFAULT_LOGICAL_OPERATOR = 'and'
export const DEFAULT_ERROR_HANDLE_MODE = 'terminated'

// Container sizing
export const MIN_LOOP_WIDTH = 400
export const MIN_LOOP_HEIGHT = 300
export const LOOP_PADDING = 40
export const CHILD_DRAG_PADDING = 20

// Visual
export const LOOP_BORDER_COLOR = '#6366f1'
export const LOOP_BACKGROUND_COLOR = 'rgba(99, 102, 241, 0.05)'
export const LOOP_BORDER_STYLE = 'dashed'
export const LOOP_BORDER_WIDTH = 2
```

---

## Error Handling

### Common Errors

| Error | Cause | Resolution |
|-------|-------|------------|
| `Invalid loop count` | loop_count < 1 or > MAX_COUNT | Set to valid range [1, MAX_COUNT] |
| `Missing start node` | start_node_id is empty or invalid | Ensure loop-start node exists |
| `Invalid break condition` | Missing variable or operator | Complete all required fields |
| `Duplicate variable label` | Two loop variables have same label | Rename one variable |
| `Type mismatch` | Comparison value type doesn't match variable type | Convert value or fix selector |
| `Circular reference` | Loop variable references itself | Remove circular dependency |
| `Execution timeout` | Single iteration exceeds timeout | Optimize child nodes or increase timeout |

### Error Modes

```typescript
enum ErrorHandleMode {
  TERMINATED = 'terminated',   // Stop entire workflow
  CONTINUE = 'continue',        // Continue to next iteration
  REMOVE_ABNORMAL = 'remove-abnormal-output'  // Skip failed iteration output
}
```

---

## Testing Checklist

### Unit Tests

- [ ] Loop variable initialization (constant values)
- [ ] Loop variable initialization (variable references)
- [ ] Break condition evaluation (AND logic)
- [ ] Break condition evaluation (OR logic)
- [ ] Nested sub-conditions for objects
- [ ] Pre-loop break condition (skip entire loop)
- [ ] Mid-loop break condition (early exit)
- [ ] Output accumulation (answer concatenation)
- [ ] Output accumulation (other outputs overwritten)
- [ ] Loop variable updates across iterations
- [ ] Metadata collection (duration map, variable map)
- [ ] LLM usage aggregation
- [ ] Error handling (continue mode)
- [ ] Error handling (terminated mode)

### Integration Tests

- [ ] Loop with LLM node (token tracking)
- [ ] Loop with tool node (external API calls)
- [ ] Loop with condition node (branching inside loop)
- [ ] Nested loops (loop inside loop)
- [ ] Loop with parallel branches
- [ ] Loop with answer node (concatenation)
- [ ] Loop with variable aggregator (cross-iteration)
- [ ] Loop with code node (custom logic)

### UI Tests

- [ ] Add/remove loop variables
- [ ] Add/remove break conditions
- [ ] Toggle logical operator
- [ ] Update loop count (slider + input sync)
- [ ] Container auto-resize on child add
- [ ] Container auto-resize on child move
- [ ] Child node drag constraints
- [ ] Variable selector dropdown (show valid variables)
- [ ] Comparison operator dropdown (type-based filtering)
- [ ] Validation error messages
- [ ] Execution progress indicator
- [ ] Iteration log display
- [ ] Metrics display (tokens, cost, duration)

---

## Migration Notes

### From React to Vue

**Key Differences**:
1. **State Management**: Replace `useState` with `ref` / `reactive`
2. **Effects**: Replace `useEffect` with `watch` / `watchEffect`
3. **Memoization**: Replace `useMemo` with `computed`
4. **Callbacks**: Replace `useCallback` with `methods` or `computed` returning functions
5. **Props**: Use `defineProps` with TypeScript interface
6. **Events**: Use `defineEmits` for parent communication
7. **Immer**: Use Vue's reactive system (no need for Immer)

**React Hook → Vue Composable Mapping**:
```
useConfig → useLoopNodeConfig
useInteractions → useLoopNodeResize + useLoopDragConstraint
useWorkflowNodeLoopStarted → onMounted + eventBus.on('loop-started')
useWorkflowNodeLoopNext → onMounted + eventBus.on('loop-next')
useWorkflowNodeLoopFinished → onMounted + eventBus.on('loop-succeeded')
```

**Component Structure**:
```vue
<template>
  <div class="loop-node-container" :style="containerStyle">
    <LoopPlaceholder v-if="isEmpty" />
    <LoopStartNode :id="node.start_node_id" />
    <slot name="children" />
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import type { LoopNodeType } from './types'

const props = defineProps<{
  node: LoopNodeType
}>()

const containerStyle = computed(() => ({
  width: `${props.node.width}px`,
  height: `${props.node.height}px`,
  borderColor: LOOP_BORDER_COLOR,
  backgroundColor: LOOP_BACKGROUND_COLOR
}))

const isEmpty = computed(() =>
  !props.node._children || props.node._children.length === 0
)
</script>
```

---

## API Reference

### Backend Endpoints

**Execute Loop Node** (handled by workflow execution engine)
```
POST /api/workflows/{workflow_id}/run
```

**Get Loop Execution Results**
```
GET /api/workflows/runs/{run_id}/nodes/{node_id}
```

Response includes `metadata.LOOP_VARIABLE_MAP` and `metadata.LOOP_DURATION_MAP`.

---

## Appendix

### Example: Counter Loop

```json
{
  "id": "loop_counter",
  "type": "loop",
  "start_node_id": "loop_start_1",
  "loop_count": 5,
  "logical_operator": "or",
  "break_conditions": [
    {
      "id": "break_at_5",
      "variable_selector": ["loop_counter", "count"],
      "comparison_operator": ">=",
      "value": "5",
      "varType": "number"
    }
  ],
  "loop_variables": [
    {
      "id": "var_count",
      "label": "count",
      "var_type": "number",
      "value_type": "constant",
      "value": 0
    }
  ],
  "_children": ["loop_start_1", "code_increment"]
}
```

### Example: Array Iteration Loop

```json
{
  "id": "loop_items",
  "type": "loop",
  "start_node_id": "loop_start_2",
  "loop_count": 100,
  "logical_operator": "and",
  "break_conditions": [],
  "loop_variables": [
    {
      "id": "var_index",
      "label": "index",
      "var_type": "number",
      "value_type": "constant",
      "value": 0
    },
    {
      "id": "var_items",
      "label": "items",
      "var_type": "array[string]",
      "value_type": "variable",
      "value": ["input_node", "item_list"]
    },
    {
      "id": "var_current",
      "label": "current_item",
      "var_type": "string",
      "value_type": "constant",
      "value": ""
    }
  ],
  "_children": ["loop_start_2", "llm_process_item"]
}
```

### Example: Conditional Break Loop

```json
{
  "id": "loop_search",
  "type": "loop",
  "start_node_id": "loop_start_3",
  "loop_count": 10,
  "logical_operator": "or",
  "break_conditions": [
    {
      "id": "found_result",
      "variable_selector": ["search_node", "found"],
      "comparison_operator": "is",
      "value": true,
      "varType": "boolean"
    },
    {
      "id": "max_attempts",
      "variable_selector": ["loop_search", "attempts"],
      "comparison_operator": ">=",
      "value": "3",
      "varType": "number"
    }
  ],
  "loop_variables": [
    {
      "id": "var_attempts",
      "label": "attempts",
      "var_type": "number",
      "value_type": "constant",
      "value": 0
    }
  ],
  "_children": ["loop_start_3", "search_node", "increment_node"]
}
```

---

## Glossary

- **Container Node**: Node type that contains and orchestrates child nodes
- **Sub-graph**: Set of child nodes executed within a container
- **Iteration**: Single execution pass through the loop sub-graph
- **Loop Variable**: Variable that persists and updates across iterations
- **Break Condition**: Rule that determines early loop exit
- **Variable Selector**: Array path referencing a variable `[node_id, var_name]`
- **Logical Operator**: Combinator for multiple conditions (AND/OR)
- **Comparison Operator**: Operator for comparing values (=, >, contains, etc.)
- **Output Accumulation**: Aggregating results across iterations
- **Variable Pool**: Shared variable storage across loop iterations

---

## Version History

- **v1.0**: Initial loop node specification based on Dify implementation

---

## References

- Dify Loop Node Implementation: `api/core/workflow/nodes/loop/`
- Dify Loop Node UI: `web/app/components/workflow/nodes/loop/`
- Loop Node Tests: `api/tests/unit_tests/core/workflow/graph_engine/`
