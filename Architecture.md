# Architecture

Technical overview of the Grafana Dynamic Search Panel plugin.

## Overview

The plugin is a frontend-only Grafana panel plugin built with React and TypeScript. It queries Prometheus-compatible datasources and updates dashboard variables based on user selection.

## Component Structure

```
src/
├── module.ts                 # Plugin registration and panel options
├── types.ts                  # TypeScript interfaces
├── utils.ts                  # Query building and regex transformation
└── components/
    ├── DynamicSearchPanel.tsx    # Main panel component
    ├── DataSourcePickerEditor.tsx # Datasource selector
    ├── RegexEditor.tsx           # Regex input with validation
    ├── QueryPreview.tsx          # Shows built query
    └── ErrorBoundary.tsx         # Error handling wrapper
```

## Data Flow

```
User Types Input
       |
       v
Debounce (350ms)
       |
       v
Build Query (label_values, label_names, or metrics)
       |
       v
Call Datasource API (metricFindQuery)
       |
       v
Filter Results (client-side)
       |
       v
Apply Regex Transform (if configured)
       |
       v
Limit Results (maxResults)
       |
       v
Display in Dropdown
       |
       v
User Selects Value
       |
       v
Update Dashboard Variable (locationService)
       |
       v
Other Panels Refresh
```

## Key Features

### Debouncing
- 350ms delay before making API calls
- Prevents excessive requests during typing
- Uses Promise-based debounce with cleanup

### Request Cancellation
- AbortController cancels in-flight requests
- Prevents race conditions with rapid typing
- Request ID tracking for deduplication

### Regex Transformation
- Compiled once per render cycle (useMemo)
- First capture group used as output
- Graceful fallback to original value on no match

### Variable Updates
- Uses Grafana locationService for URL updates
- Partial update preserves other variables
- Triggers automatic panel refresh

## Dependencies

| Package | Purpose |
|---------|---------|
| @grafana/data | Data types, PanelPlugin |
| @grafana/ui | UI components (Combobox, Icon) |
| @grafana/runtime | Datasource access, location service |
| @emotion/css | Styling with theme support |

## Performance Considerations

1. **Memoization**: Panel component wrapped in React.memo
2. **Compiled Regex**: Cached in useMemo to avoid recompilation
3. **Abort Controller**: Cancels stale requests
4. **Debounce**: Reduces API call frequency
5. **Client-side Filtering**: Reduces server load for large result sets

