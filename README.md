# awesome-chi

Chi resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [go-chi/chi](https://github.com/go-chi/chi)
- [go-chi.io](https://go-chi.io/)
- [pkg.go.dev/net/http](https://pkg.go.dev/net/http)
- [pkg.go.dev/net/http/httptest](https://pkg.go.dev/net/http/httptest)

## Practical comparison

Attach request IDs to a route group and verify that a missing route returns a stable JSON error.

Compare standard ServeMux and Chi for nested middleware ordering.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
