# Troubleshooting

Common issues and solutions for the Grafana Dynamic Search Panel.

## No Results Found

### Symptoms
- Search returns no results
- "No results found" message appears

### Solutions

1. **Check minimum characters**: Default is 3. Ensure you've typed enough characters.

2. **Verify metric exists**: Open Prometheus UI and run:
   ```promql
   {__name__="your_metric"}
   ```

3. **Check label exists**: Verify the label name is correct:
   ```promql
   label_values(your_metric, your_label)
   ```

4. **Test in Grafana Explore**: Use the same query in Explore to validate.

## Variable Not Updating

### Symptoms
- Selection works but dashboard panels don't refresh
- URL doesn't change after selection

### Solutions

1. **Check variable name**: Ensure "Target Variable" matches the dashboard variable name exactly (without `$`).

2. **Verify variable exists**: The panel shows a warning if the variable is not found.

3. **Check variable type**: Must be a "Text box" variable, not "Query" or "Custom".

## Configuration Required Warning

### Symptoms
- Panel shows "Configuration required" message

### Solutions

Ensure all required fields are configured:
- Datasource: Select a Prometheus-compatible datasource
- Metric: Enter a valid metric name
- Label: Required for "Label values" query type
- Target Variable: Name of the dashboard variable to update

## Invalid Regex Error

### Symptoms
- "Invalid regex" error in panel footer
- Results not transforming as expected

### Solutions

1. **Check syntax**: Common issues:
   - Unescaped special characters: `[`, `]`, `(`, `)`, `.`
   - Missing closing brackets

2. **Test your regex**: Use the built-in regex tester in panel options.

3. **Use capture groups**: The plugin uses the first capture group `(.*)`:
   ```
   Correct: ^/api/(.*)
   Wrong:   ^/api/.*
   ```

## Slow Search Performance

### Symptoms
- Long delay before results appear
- High CPU usage in browser

### Solutions

1. **Add metric filter**: Always specify a metric to narrow down the search scope.

2. **Reduce maxResults**: Limit results to 100-500 for faster rendering.

3. **Use specific labels**: Query specific labels instead of all label names.

4. **Check Prometheus performance**: Large cardinality labels are slow to query.

## Panel Not Loading

### Symptoms
- Blank panel or error state
- "Something went wrong" message

### Solutions

1. **Check browser console**: Look for JavaScript errors.

2. **Verify Grafana version**: Requires Grafana 11.6.0 or later.

3. **Check datasource connectivity**: Ensure Prometheus is accessible.

4. **Click "Try again"**: The error boundary provides a retry button.

## Still Having Issues?

1. Check the [GitHub Issues](https://github.com/matheus-meneses/grafana-dynamic-search/issues) for similar problems.

2. [Report a bug](https://github.com/matheus-meneses/grafana-dynamic-search/issues/new?template=bug_report.md) with:
   - Grafana version
   - Plugin version
   - Steps to reproduce
   - Browser console errors

