# Design: Walmart Voice Navigation Assistant

## Architecture Overview

The system follows a client-server architecture with a Flask backend and browser-based frontend. The design emphasizes modularity with separate concerns for NLP processing, pathfinding, voice generation, and store mapping.

### High-Level Components

```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend (Browser)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Voice Input  │  │ Map Display  │  │   History    │      │
│  │  (Web API)   │  │   (Canvas)   │  │  (Sidebar)   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │ HTTP POST
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      Flask Application                       │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                   Route Handler                       │   │
│  │              (app.py - index route)                   │   │
│  └──────────────────────────────────────────────────────┘   │
│           │              │              │              │     │
│           ▼              ▼              ▼              ▼     │
│  ┌──────────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │     NLP      │ │   Store  │ │Navigation│ │  Voice   │   │
│  │  Processor   │ │  Mapping │ │  Engine  │ │Generator │   │
│  └──────────────┘ └──────────┘ └──────────┘ └──────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Component Design

### 1. NLP Processor (`utils/nlp_processor.py`)

**Purpose**: Extract structured entities from natural language voice input.

**Design Decisions**:
- Uses spaCy with entity ruler for pattern-based entity recognition
- Separates product patterns from location patterns (aisles, entrance)
- Implements role detection (Source vs Destination) using contextual keywords

**Key Functions**:

```python
def extract_entities(text: str) -> List[Dict[str, Any]]
```
- Input: Raw voice text
- Output: List of entities with text, label, and role
- Algorithm:
  1. Parse text with spaCy NLP pipeline
  2. Filter entities to Product, Aisle, or Entrance labels
  3. Analyze 3 tokens before entity for role keywords
  4. Assign Source or Destination role based on context
  5. Normalize entity text (uppercase for aisles, lowercase for products)

**Entity Types**:
- `Product`: Recognized product names (24 products supported)
- `Aisle`: Alphanumeric identifiers (A1-D3 format)
- `Entrance`: Store entrance location

**Role Detection**:
- Source keywords: "from", "at", "starting", "start", "in"
- Destination keywords: "to", "buy", "need", "get", "go", "towards", "into", "find", "reach"

### 2. Store Mapping (`utils/store_mapping.py`)

**Purpose**: Maintain store layout and product-to-location mappings.

**Data Structures**:

```python
store_grid: List[List[str]]  # 8x10 grid representing store layout
shelf_and_products: Dict[str, List[str]]  # Aisle to products mapping
shelf_position: Dict[str, Tuple[int, int]]  # Aisle to coordinates
product_position: Dict[str, Tuple[int, int]]  # Product to coordinates
entrance_position: Tuple[int, int]  # Entrance coordinates
```

**Grid Layout**:
- 8 rows × 10 columns
- Cell types:
  - `'_'`: Walkable empty space
  - `'entrance'`: Store entrance
  - `'A1'`, `'B2'`, etc.: Aisle identifiers (non-walkable)

**Design Rationale**:
- Grid-based representation simplifies pathfinding
- Separation of shelf positions and product mappings allows easy reconfiguration
- Pre-computed position dictionaries optimize lookup performance

**Key Functions**:

```python
def find_product_location(product: str) -> Optional[Tuple[int, int]]
```
- Returns grid coordinates for a given product name
- Returns None if product not found

### 3. Navigation Engine (`utils/navigation.py`)

**Purpose**: Compute optimal paths and generate turn-by-turn directions.

**Pathfinding Algorithm**: Breadth-First Search (BFS)

**Design Rationale**:
- BFS guarantees shortest path in unweighted grid
- Simple to implement and debug
- Adequate performance for small store grids (8×10)

**Key Functions**:

```python
def is_walkable(cell: str) -> bool
```
- Determines if a grid cell can be traversed
- Walkable: `'_'` or `'entrance'`

```python
def get_adjacent_walkable(grid: List[List[str]], pos: Tuple[int, int]) -> Optional[Tuple[int, int]]
```
- Finds nearest walkable cell adjacent to a non-walkable position (aisle)
- Checks 4 directions: down, down, left, left (prioritizes certain directions)
- Returns first walkable neighbor found

```python
def compute_path(grid: List[List[str]], source: Tuple[int, int], dest: Tuple[int, int]) -> Optional[List[Tuple[int, int]]]
```
- Input: Grid, source coordinates, destination coordinates
- Output: List of coordinates representing path, or None if no path exists
- Algorithm:
  1. Find adjacent walkable cells for source and destination
  2. Initialize BFS queue with start position and path
  3. Mark visited cells to avoid cycles
  4. Explore 4 directions (up, down, left, right)
  5. Return path when destination reached
  6. Return None if queue exhausted without finding path

```python
def generate_directions(path: List[Tuple[int, int]]) -> List[str]
```
- Input: List of coordinate pairs representing path
- Output: List of human-readable direction strings
- Algorithm:
  1. Initialize facing direction (index 0 = down)
  2. For each step in path:
     - Calculate movement vector
     - Determine target direction index
     - Calculate turn delta (0=forward, 1=left, 2=around, 3=right)
     - Generate appropriate instruction
     - Update current facing direction
  3. Append arrival message

**Direction Vectors**:
- Index 0: (1, 0) - Down
- Index 1: (0, 1) - Right
- Index 2: (-1, 0) - Up
- Index 3: (0, -1) - Left

### 4. Voice Generator (`utils/voice_generator.py`)

**Purpose**: Convert text directions to audio files.

**Technology**: Google Text-to-Speech (gTTS) + pydub

**Key Functions**:

```python
def generate_welcome_audio() -> None
```
- Creates welcome message audio file
- Saves to `static/audio/welcome.mp3`

```python
def generate_voice(instructions: List[str], output_path: str = 'static/audio/final_instructions.mp3') -> str
```
- Input: List of instruction strings
- Output: Path to generated audio file
- Algorithm:
  1. Generate individual MP3 files for each instruction
  2. Load each file as AudioSegment
  3. Concatenate with 600ms pauses between instructions
  4. Export combined audio to output path
  5. Clean up temporary files
  6. Return output path

**Design Rationale**:
- Individual instruction files allow for pause insertion
- Temporary file cleanup prevents disk bloat
- 600ms pause provides natural pacing for comprehension

### 5. Flask Application (`app.py`)

**Purpose**: Orchestrate components and handle HTTP requests.

**Session Management**:
- Uses Flask sessions with secret key
- Stores chat history for navigation history feature

**Route Handler**: `GET/POST /`

**GET Request Flow**:
1. Initialize empty chat history if not exists
2. Set `play_welcome = True`
3. Render template with welcome audio

**POST Request Flow**:
1. Extract voice text from form
2. Call `extract_entities()` to parse input
3. Determine source and destination from entities:
   - Check role (Source/Destination)
   - Check label (Product/Aisle/Entrance)
   - Lookup coordinates using store mapping
4. If both source and destination found:
   - Call `compute_path()` to find route
   - Call `generate_directions()` to create instructions
   - Call `generate_voice()` to create audio
   - Convert path to route coordinates for frontend
   - Append to chat history
5. If path not found or entities missing:
   - Flash error message
6. Render template with audio URL and route data

**Data Flow**:
```
Voice Text → Entities → Coordinates → Path → Directions → Audio + Visual Route
```

### 6. Frontend (`templates/index.html`)

**Design Philosophy**: Single-page application with progressive enhancement

**Key UI Components**:

#### Voice Input
- Large circular microphone button (400×400px)
- Pulsing glow animation for visual feedback
- Uses Web Speech Recognition API
- Hidden during route display

#### Map Display
- 10×8 CSS Grid matching store layout
- Cell types with distinct styling:
  - Aisle cells: Blue gradient
  - Entrance: Green gradient
  - Start position: Green radial gradient
  - End position: Blue radial gradient
  - Path cells: Red-pink gradient
- Hover effects for interactivity
- Hidden by default, shown when route calculated

#### Sidebar History
- Slide-in panel from right
- Displays previous searches
- Clickable entries show directions in alert
- Hamburger menu toggle

**JavaScript Behavior**:

```javascript
function startRecording()
```
- Hides microphone button
- Initializes Speech Recognition
- Captures transcript and submits form
- Handles errors and restores button

```javascript
window.onload
```
- Renders store grid dynamically
- Applies path styling to cells
- Manages audio playback lifecycle
- Shows/hides UI elements based on state

**State Management**:
1. Initial: Microphone visible, map hidden
2. Recording: Microphone hidden
3. Route Display: Map visible, audio playing
4. Completion: Map hidden, microphone visible

## Data Models

### Entity
```python
{
    "text": str,        # Entity text (normalized)
    "label": str,       # "Product" | "Aisle" | "Entrance"
    "role": str | None  # "Source" | "Destination" | None
}
```

### Chat History Entry
```python
{
    "user": str,                    # Original voice input
    "bot": {
        "products": List[str],      # Identified products
        "aisles": List[str],        # Identified aisles
        "directions": List[str]     # Generated instructions
    }
}
```

### Route Coordinate
```python
{
    "x": int,  # Column index
    "y": int,  # Always 0 (2D grid)
    "z": int   # Row index
}
```

## Algorithms

### BFS Pathfinding
- **Time Complexity**: O(rows × cols)
- **Space Complexity**: O(rows × cols) for visited array
- **Optimality**: Guarantees shortest path

### Entity Role Detection
- **Time Complexity**: O(n) where n = number of tokens
- **Context Window**: 3 tokens before entity
- **Fallback**: No role assigned if no keywords found

### Direction Generation
- **Time Complexity**: O(p) where p = path length
- **State Tracking**: Current facing direction
- **Relative Directions**: All turns relative to current orientation

## Error Handling

### NLP Errors
- No entities found: Flash "Source or destination not identified"
- Ambiguous input: First matching entity used

### Pathfinding Errors
- No path exists: Flash "Path not found"
- Invalid coordinates: Returns None, triggers error message

### Voice Recognition Errors
- Browser not supported: Alert with error message
- Recognition failure: Alert and restore microphone button
- No speech detected: Timeout handled by browser API

### Audio Generation Errors
- TTS failure: Exception propagates to Flask error handler
- File I/O errors: Temporary files cleaned up in finally block

## Performance Considerations

### Optimization Strategies
1. **Pre-computed Mappings**: Product and shelf positions calculated at module load
2. **Session Storage**: Chat history stored in server-side session, not database
3. **Audio Caching**: Cache-busting timestamp prevents stale audio playback
4. **Lazy Map Rendering**: Grid only rendered when route exists

### Scalability Limitations
- Single-threaded Flask (development mode)
- In-memory session storage
- Synchronous audio generation
- No request queuing

### Production Recommendations
- Use Gunicorn with multiple workers
- Implement Redis for session storage
- Add async audio generation with Celery
- Cache audio files with CDN

## Security Considerations

### Current Implementation
- Secret key for session signing (hardcoded - not production-ready)
- No authentication or authorization
- No input sanitization beyond spaCy parsing
- No rate limiting

### Recommendations
1. Move secret key to environment variable
2. Implement CSRF protection
3. Add rate limiting for voice requests
4. Sanitize user input before storage
5. Implement content security policy
6. Use HTTPS in production

## Testing Strategy

### Unit Tests
- `test_extract_entities()`: Verify entity recognition and role detection
- `test_compute_path()`: Validate pathfinding with various scenarios
- `test_generate_directions()`: Check direction generation accuracy
- `test_find_product_location()`: Verify product lookup

### Integration Tests
- End-to-end navigation flow
- Voice input to audio output
- Session management
- Error handling paths

### Property-Based Tests
Property-based testing framework: **Hypothesis** (Python)

#### Property 1: Path Validity
**Validates**: Requirements 2.1, 2.2

For any valid source and destination in the store grid, if a path is returned, then:
- All cells in the path must be walkable
- The path must be continuous (each step is adjacent to the next)
- The path must start at or adjacent to the source
- The path must end at or adjacent to the destination

```python
@given(source=valid_positions(), dest=valid_positions())
def test_path_validity(source, dest):
    path = compute_path(store_grid, source, dest)
    if path is not None:
        assert all(is_walkable(store_grid[r][c]) for r, c in path)
        assert all(is_adjacent(path[i], path[i+1]) for i in range(len(path)-1))
```

#### Property 2: Path Optimality
**Validates**: Requirements 2.1

For any valid source and destination, the returned path should be a shortest path:
- No shorter valid path exists between the same endpoints

```python
@given(source=valid_positions(), dest=valid_positions())
def test_path_optimality(source, dest):
    path = compute_path(store_grid, source, dest)
    if path is not None:
        # BFS guarantees shortest path
        assert len(path) == shortest_path_length(store_grid, source, dest)
```

#### Property 3: Entity Extraction Consistency
**Validates**: Requirements 1.1, 1.2, 1.3

For any text containing known products or aisles, the entity extractor should:
- Always recognize the same entity from the same text
- Return entities in order of appearance
- Assign consistent labels to entity types

```python
@given(text=text_with_entities())
def test_entity_extraction_consistency(text):
    entities1 = extract_entities(text)
    entities2 = extract_entities(text)
    assert entities1 == entities2
    assert all(e['label'] in ['Product', 'Aisle', 'Entrance'] for e in entities1)
```

#### Property 4: Direction Completeness
**Validates**: Requirements 3.1, 3.2, 3.4

For any valid path, the generated directions should:
- Have at least one instruction
- End with an arrival message
- Have one instruction per path segment (except last)

```python
@given(path=valid_paths())
def test_direction_completeness(path):
    directions = generate_directions(path)
    assert len(directions) >= 1
    assert "arrived" in directions[-1].lower()
    assert len(directions) == len(path)  # One per step + arrival
```

#### Property 5: Role Detection Symmetry
**Validates**: Requirements 1.4

For any entity in text, if source keywords precede it, it should be marked as Source; if destination keywords precede it, it should be marked as Destination:

```python
@given(entity=entities(), keyword=source_keywords())
def test_source_role_detection(entity, keyword):
    text = f"{keyword} {entity}"
    entities = extract_entities(text)
    if entities:
        assert entities[0]['role'] == 'Source'

@given(entity=entities(), keyword=destination_keywords())
def test_destination_role_detection(entity, keyword):
    text = f"{keyword} {entity}"
    entities = extract_entities(text)
    if entities:
        assert entities[0]['role'] == 'Destination'
```

#### Property 6: Audio Generation Idempotence
**Validates**: Requirements 4.2, 4.3

Generating audio for the same instructions multiple times should produce files of similar duration:

```python
@given(instructions=lists(text(), min_size=1, max_size=10))
def test_audio_generation_idempotence(instructions):
    path1 = generate_voice(instructions, 'test1.mp3')
    path2 = generate_voice(instructions, 'test2.mp3')
    duration1 = get_audio_duration(path1)
    duration2 = get_audio_duration(path2)
    assert abs(duration1 - duration2) < 0.5  # Within 500ms
```

#### Property 7: Grid Coordinate Validity
**Validates**: Requirements 8.1, 8.2

All product and aisle positions must be within grid bounds:

```python
@given(product=sampled_from(product_keywords))
def test_product_position_validity(product):
    pos = find_product_location(product)
    if pos is not None:
        row, col = pos
        assert 0 <= row < len(store_grid)
        assert 0 <= col < len(store_grid[0])
```

#### Property 8: Path Reversibility
**Validates**: Requirements 2.1, 2.2

If a path exists from A to B, a path should exist from B to A with the same length:

```python
@given(source=valid_positions(), dest=valid_positions())
def test_path_reversibility(source, dest):
    path_forward = compute_path(store_grid, source, dest)
    path_backward = compute_path(store_grid, dest, source)
    if path_forward is not None:
        assert path_backward is not None
        assert len(path_forward) == len(path_backward)
```

## Future Enhancements

### Phase 2 Features
1. **Multi-stop routing**: Navigate to multiple products in optimal order
2. **Real-time location tracking**: GPS/beacon integration for live position
3. **Product availability**: Show in-stock status
4. **Shopping list integration**: Import lists from mobile app

### Phase 3 Features
1. **Multi-language support**: Spanish, French, Mandarin
2. **Accessibility improvements**: Screen reader optimization, high contrast mode
3. **Offline mode**: Progressive Web App with cached maps
4. **Analytics**: Track popular products and navigation patterns

## Dependencies

### Backend
- Flask 2.x: Web framework
- spaCy 3.x: NLP processing
- gTTS: Text-to-speech
- pydub: Audio manipulation
- gunicorn: Production WSGI server

### Frontend
- Web Speech API: Voice recognition
- CSS Grid: Layout
- Vanilla JavaScript: No framework dependencies

### Development
- pytest: Unit testing
- hypothesis: Property-based testing
- black: Code formatting
- mypy: Type checking

## Deployment Architecture

### Development
```
Flask Development Server (port 5000)
└── Single process, auto-reload enabled
```

### Production
```
Nginx (reverse proxy)
└── Gunicorn (4 workers)
    └── Flask Application
        ├── Static files served by Nginx
        └── Audio files cached with CDN
```

## Configuration

### Environment Variables
```
FLASK_SECRET_KEY: Session signing key
FLASK_ENV: development | production
AUDIO_CACHE_DIR: Path to audio file storage
MAX_AUDIO_CACHE_SIZE: Maximum cache size in MB
```

### Store Configuration
Store layout and product mappings are code-based in `utils/store_mapping.py`. Future versions should externalize to JSON/YAML configuration files.

## Monitoring and Logging

### Metrics to Track
- Voice recognition success rate
- Average path calculation time
- Audio generation time
- Most requested products
- Navigation completion rate

### Logging Strategy
- INFO: Successful navigation requests
- WARNING: Path not found, entity extraction failures
- ERROR: Audio generation failures, system errors
- DEBUG: Detailed pathfinding steps, entity details

## Conclusion

This design provides a solid foundation for a voice-activated store navigation system. The modular architecture allows for easy testing and future enhancements. The use of established algorithms (BFS) and libraries (spaCy, gTTS) ensures reliability while keeping complexity manageable.
