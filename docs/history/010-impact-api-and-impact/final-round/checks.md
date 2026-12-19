GATE: PASS
COMMITS: arch-api=2a7a75d50e423b5d6600cc55ea5040ca7c5c360c arch-web=229d2e90b293b304236c042400591053af55806d

## Summary
- arch-api: PASS — checks exit 0 in 13s, commit 2a7a75d
- arch-web: PASS — checks exit 0 in 3s, commit 229d2e9

## arch-api (repos/arch-api)
Protected paths: none changed.
Checks: exit 0 in 13s. Last 60 lines of checks-arch-api.log:

```

== go version
go version go1.27.2 darwin/arm64

== go vet ./...

== go tool golangci-lint run ./...
0 issues.

== go test -count=1 ./...
ok  	github.com/CliXiD/arch-api/cmd/arch-api	0.518s
?   	github.com/CliXiD/arch-api/cmd/openapi	[no test files]
ok  	github.com/CliXiD/arch-api/internal/auth	1.003s
?   	github.com/CliXiD/arch-api/internal/auth/authtest	[no test files]
ok  	github.com/CliXiD/arch-api/internal/config	0.372s
ok  	github.com/CliXiD/arch-api/internal/db	0.394s
?   	github.com/CliXiD/arch-api/internal/db/dbq	[no test files]
ok  	github.com/CliXiD/arch-api/internal/health	0.361s
ok  	github.com/CliXiD/arch-api/internal/httpapi	6.879s
ok  	github.com/CliXiD/arch-api/internal/model	0.372s
ok  	github.com/CliXiD/arch-api/internal/observability	0.480s
?   	github.com/CliXiD/arch-api/migrations	[no test files]

== go build ./...

== make openapi-check
```

## arch-web (repos/arch-web)
Protected paths: none changed.
Checks: exit 0 in 3s. Last 60 lines of checks-arch-web.log:

```
== node v26.13.0

== pm run lint

> arch-web@0.1.0 lint /Users/khajonpot/Documents/codes/arch-hub/.worktrees/010-impact-api-and-impact/arch-web
> eslint .


== pm run typecheck

> arch-web@0.1.0 typecheck /Users/khajonpot/Documents/codes/arch-hub/.worktrees/010-impact-api-and-impact/arch-web
> tsc --noEmit


== pm run test

> arch-web@0.1.0 test /Users/khajonpot/Documents/codes/arch-hub/.worktrees/010-impact-api-and-impact/arch-web
> vitest run


 RUN  v5.1.0 /Users/khajonpot/Documents/codes/arch-hub/.worktrees/010-impact-api-and-impact/arch-web


 Test Files  7 passed (7)
      Tests  43 passed (43)
   Start at  21:16:51
   Duration  977ms (environment 56%, tests 19%, setup 18%, import 5%, transform 2%)


== pm run build

> arch-web@0.1.0 build /Users/khajonpot/Documents/codes/arch-hub/.worktrees/010-impact-api-and-impact/arch-web
> vite build

[36mvite v8.3.6 [32mbuilding client environment for production...[36m[39m
transforming...
✓ 109 modules transformed.
rendering chunks...
computing gzip size...
dist/index.html                             0.40 kB │ gzip:   0.26 kB
dist/assets/elk-worker.min-CrqHDrIe.js  1,634.90 kB
dist/assets/index-DAYz0tb0.css             28.48 kB │ gzip:   5.86 kB
dist/assets/index-DpMXEFBh.js             690.36 kB │ gzip: 220.19 kB

[32m✓ built in 113ms[39m
[33m[plugin builtin:vite-reporter] 
(!) Some chunks are larger than 500 kB after minification. Consider:
- Using dynamic import() to code-split the application
- Use build.rolldownOptions.output.codeSplitting to improve chunking: https://rolldown.rs/reference/OutputOptions.codeSplitting
- Adjust chunk size limit for this warning via build.chunkSizeWarningLimit.[39m
[33m[33m[MODULE_LEVEL_DIRECTIVE] [0mThe semantics of the module level directive "use no memo" in "node_modules/.pnpm/react-compiler-runtime@1.0.0_react@19.3.1/node_modules/react-compiler-runtime/dist/index.js" may not be preserved when bundling.
    [38;5;246m╭[0m[38;5;246m─[0m[38;5;246m[[0m node_modules/.pnpm/react-compiler-runtime@1.0.0_react@19.3.1/node_modules/react-compiler-runtime/dist/index.js:14:1 [38;5;246m][0m
    [38;5;246m│[0m
 [38;5;246m14 │[0m "use no memo";
 [38;5;240m   │[0m ───────┬──────  
 [38;5;240m   │[0m        ╰──────── module level directive may not be preserved
 [38;5;240m   │[0m 
 [38;5;240m   │[0m [38;5;115mHelp[0m: For more information, see https://rolldown.rs/in-depth/directives#other-directives
[38;5;246m────╯[0m
[39m
```
