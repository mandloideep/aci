# AWS Cloud Institute Notes Guidelines

This guide explains how to use and maintain this Hugo site for your studies.

> [!IMPORTANT]
> **RULE FOR AI ASSISTANT**: Before creating or editing any note files, **ALWAYS** check this file ("GUIDELINES.md") to ensure you are using the correct features and file structure.

## Site Structure

The site follows a hierarchical structure to keep your notes organized:

```mermaid
graph TD
    A[Notes Root] --> B[Semester 1]
    B --> C[Course 1]
    C --> D[Week 1]
    C --> E[Week 2]
    C --> F[...]
    B --> G[Course 2]
    B --> H[Course 3]
```

## How to Create New Notes

### 1. Adding a New Week
Create a new `.md` file in the course directory:
`content/notes/semester-X/course-Y/week-Z.md`

### 2. Adding a New Course
1. Create a directory: `content/notes/semester-X/course-Y/`
2. Create an `_index.md` file in that directory.

### 3. Maintaining the "Overall Course Note"
The `_index.md` file in each course folder serves as your **Overall Course Note**.
- **Utility**: Use it to consolidate concepts that are hard to remember.
- **Maintenance**: After finishing a week's notes, copy the most important definitions or diagrams to the course `_index.md`.

## Hextra Feature Reference

Use these features to beautify your notes and make them easier to study.

### 1. Callouts (Admonitions)
Use these for warnings, tips, and key takeaways.

```markdown
> [!NOTE]
> Useful information that users should know, even when skimming.

> [!TIP]
> Helpful advice for doing things better or faster.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.
```

### 2. Steps
Use this for "How-to" guides or processes (e.g., "How to launch an EC2 instance").

```markdown
{{% steps %}}

### Step 1
Description of step 1.

### Step 2
Description of step 2.

{{% /steps %}}
```

### 3. Cards
Use cards to link to other related notes or external resources.

```markdown
{{< cards >}}
  {{< card link="link-to-page" title="Card Title" icon="sparkles" >}}
  {{< card link="https://aws.amazon.com" title="AWS Console" icon="cloud" >}}
{{< /cards >}}
```

### 4. File Trees
Great for showing directory structures (e.g., for Lambda function code).

```markdown
{{< filetree/container >}}
  {{< filetree/folder name="lambda-function" >}}
    {{< filetree/file name="index.js" >}}
    {{< filetree/file name="package.json" >}}
  {{< /filetree/folder >}}
{{< /filetree/container >}}
```

### 5. Mermaid Diagrams
Use heavily for architecture diagrams and flowcharts.

**Graph (Flowchart)**:
```markdown
```mermaid
graph LR
    User -->|Request| CloudFront
    CloudFront --> S3
```
```

**Sequence Diagram**:
```markdown
```mermaid
sequenceDiagram
    Client->>API Gateway: GET /users
    API Gateway->>Lambda: Invoke
    Lambda->>DynamoDB: Query
```
```

### 6. Tabs
Useful for showing code in different languages or variations.

```markdown
{{< tabs items=["Python", "Node.js"] >}}
  {{< tab >}}
  ```python
  print("Hello")
  ```
  {{< /tab >}}
  {{< tab >}}
  ```javascript
  console.log("Hello");
  ```
  {{< /tab >}}
{{< /tabs >}}

> [!WARNING]
> **Build Error**: If your tab names have **spaces** (e.g., "AWS CLI"), you generally must quote the entire list to prevent Hugo from splitting arguments.
>
> **Incorrect**: `items=["AWS CLI", "AWS SDK"]` (Causes "Cannot mix named and positional parameters")
> **Correct**: `items='["AWS CLI", "AWS SDK"]'` (Wrap the whole list in single quotes)

```
### 7. Icons
Hextra uses **Heroicons v1 (Outline)** by default. You can also add custom icons.

**Usage**:
```markdown
{{< icon "sparkles" >}}
```

**Common Icons**:
- `cloud`
- `server`
- `globe`
- `terminal`
- `code`
- `book-open`
- `play`
- `check-circle`

**Adding Custom Icons**:
1. Create `data/icons.yaml` in the project root.
2. Add SVG content:
   ```yaml
   my-custom-icon: <svg>...</svg>
   ```
3. Use it: `{{< icon "my-custom-icon" >}}`
