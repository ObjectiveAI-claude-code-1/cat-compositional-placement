# cat-compositional-placement

Evaluates the positional authority of a cat within a photograph. Scores how deliberately the cat is placed relative to the frame's geometry by analyzing centrality, focal alignment with rule-of-thirds grid lines, and distance from the edges. Returns a score from 0 (peripheral, incidental) to 1 (centered, composed, unmistakably the subject).

## Input

The function accepts a single required field:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `image` | image | Yes | A photograph containing a cat. |

The image can be any photograph — a tightly cropped portrait, a wide landscape, a professional shot, or a casual snapshot. The function makes no assumptions about image quality, resolution, or origin. It evaluates only the spatial relationship between the cat and the frame.

## Output

A **scalar score between 0 and 1** representing the cat's positional authority within the image.

| Score Range | Interpretation |
|-------------|----------------|
| **0.8 – 1.0** | The cat commands the frame. It is centered, aligned with focal structures, and well away from the edges. The image unmistakably treats the cat as its subject. |
| **0.5 – 0.8** | The cat is reasonably well-placed. It may be somewhat off-center or not perfectly aligned with focal points, but it still feels like an intentional subject rather than an afterthought. |
| **0.2 – 0.5** | The cat's placement is ambiguous. It occupies a middling position that neither commands attention nor feels fully marginalized. |
| **0.0 – 0.2** | The cat is peripheral. It is pushed to the edges, buried in a corner, or crowded against the margins — suggesting it was caught incidentally rather than framed deliberately. |

The score is the **mean** of three independently evaluated sub-scores, one for each quality described below.

## What It Evaluates

The function assesses three distinct spatial qualities. Each quality examines the cat's position from a different compositional perspective, and together they produce a complete picture of positional authority.

### 1. Centrality

Measures how close the cat is to the **geometric center** of the frame. The center is where visual attention naturally begins — a cat placed there radiates an unavoidable, regal quality that declares it as the subject. As the cat drifts away from center, this quality weakens. Centrality captures the most intuitive form of visual importance: the thing in the middle of a picture is usually what the picture is about.

- **High score**: Cat at or near the dead center of the frame.
- **Mid score**: Cat in the general middle area but noticeably off-center.
- **Low score**: Cat far from center — off to one side, in a corner, or near an edge.

### 2. Focal Alignment

Assesses whether the cat's position coincides with the **rule-of-thirds grid** — the compositionally powerful lines that divide the frame into nine regions, and the four **power point intersections** where those lines cross. Skilled photographers often place subjects at these focal structures to create dynamic, intentional compositions. This quality ensures that deliberately off-center but well-composed photographs are recognized for their sophistication rather than penalized for not being centered.

- **High score**: Cat at or very near a power point intersection.
- **Mid score**: Cat roughly along a rule-of-thirds grid line but not at an intersection.
- **Low score**: Cat not aligned with any grid line or intersection.

### 3. Marginal Distance

Evaluates the **breathing room** between the cat and the edges or corners of the frame. The margins of an image are where subjects lose their authority — a cat pressed against an edge feels like it is leaving; a cat crammed into a corner feels like an accident. This quality acts as a compositional safety net: even a cat that is neither perfectly centered nor aligned with a focal point can still feel well-placed if it has generous space around it.

- **High score**: Cat sits comfortably within the frame with ample space from all edges.
- **Mid score**: Cat is somewhat close to one edge but not severely crowded.
- **Low score**: Cat is pressed against an edge or jammed into a corner.

## Use Cases

- **Photo platform curation**: Surface the most compelling cat photographs by preferring images where the cat feels like the deliberate subject, not a background detail.
- **Photography coaching**: Provide automated feedback to amateur photographers suggesting how to reframe their shots for stronger composition.
- **Dataset curation**: Filter image datasets for computer vision training, separating images where the cat is clearly the subject from those where it appears incidentally.
- **Personal photo sorting**: Help pet owners find their best cat portraits from thousands of photos by ranking images based on how prominently the cat is framed.
- **Content moderation and ranking**: Weight compositional quality as one signal among many when ranking or recommending user-submitted cat imagery.

## Scoring Philosophy

Positional authority is about the relationship between the cat and the rectangle that contains it. This function does not evaluate image quality, focus, lighting, or the cat's appearance — only its **spatial position** within the frame's invisible compositional architecture. A blurry cat in the dead center of a frame commands more positional authority than a perfectly sharp cat tucked into a corner. Placement speaks first, and it speaks loudly.

A high score means the image says, through its geometry alone, that the cat matters. A low score means the image, whatever its other virtues, treats the cat as secondary to the space around it.