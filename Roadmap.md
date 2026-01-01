# Roadmap

This page outlines planned features and the release timeline for Grafana Dynamic Search Panel.

## v1.3.0 (Planned)

| Feature | Issue | Status |
|---------|-------|--------|
| Template variable interpolation | [#27](https://github.com/matheus-meneses/grafana-dynamic-search/issues/27) | Planned |
| Search mode selection (contains, starts with, exact) | [#29](https://github.com/matheus-meneses/grafana-dynamic-search/issues/29) | Planned |
| Result caching with TTL | [#28](https://github.com/matheus-meneses/grafana-dynamic-search/issues/28) | Planned |
| Configurable placeholder text | [#24](https://github.com/matheus-meneses/grafana-dynamic-search/issues/24) | Planned |
| Clear selection button | [#26](https://github.com/matheus-meneses/grafana-dynamic-search/issues/26) | Planned |

## v1.4.0 (Future)

| Feature | Issue | Status |
|---------|-------|--------|
| Multi-select mode | [#25](https://github.com/matheus-meneses/grafana-dynamic-search/issues/25) | Future |
| Fuzzy search | [#31](https://github.com/matheus-meneses/grafana-dynamic-search/issues/31) | Future |
| Match highlighting | [#21](https://github.com/matheus-meneses/grafana-dynamic-search/issues/21) | Future |
| Recent searches / history | [#23](https://github.com/matheus-meneses/grafana-dynamic-search/issues/23) | Future |
| Keyboard shortcuts | [#22](https://github.com/matheus-meneses/grafana-dynamic-search/issues/22) | Future |

## Future Considerations

- Multi-datasource support (Loki, InfluxDB, Elasticsearch)
- Export/import panel configuration as JSON
- Compact mode for dashboard density

## Completed

### v1.2.0 (January 2026)
- Regex transformation with live preview
- Variable existence validation
- Error boundary for graceful error handling
- Query preview in panel options

### v1.1.0 (December 2025)
- Accessibility improvements (ARIA labels)
- Performance optimizations (AbortController, debounce)

### v1.0.0 (December 2025)
- Initial release
- Real-time autocomplete
- Three query modes (Label Values, Label Names, Metrics)
- Regex transformation

