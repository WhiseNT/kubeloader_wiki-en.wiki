# Performance Monitoring Tool

KubeLoader provides a tool called PerformanceUtil for simple testing of script execution efficiency.

Example:
```javascript
function someHeavyOperation() {
    let sum = 0;
    for (let i = 0; i < 1000000; i++) {
        sum += Math.sqrt(i);
    }
    return sum;
}

Perf.start("id")
someHeavyOperation();
Perf.log("id")
```

After script execution, the log method will output information about the number of calls and execution time between start and log, helping users identify high-cost statements.