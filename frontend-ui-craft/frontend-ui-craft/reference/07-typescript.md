# D07 · TypeScript — 6 sections · 60 concepts

> Load sections on demand. IDs are stable; never renumber.

## §1 Types, inference, annotations — 11

- `TS.01.01` **Type inference** [P0] · Why: annotate less, catch more. Apply: let the compiler infer locals and return types; annotate public boundaries. Fails: `any` spreading because nothing was inferred.
- `TS.01.02` **Primitive annotations** [P0] · Why: the base contract. Apply: `string`, `number`, `boolean`, `null`, `undefined`, `bigint`, `symbol`. Fails: `String`/`Number` object types accepting wrappers.
- `TS.01.03` **Object types** [P0] · Why: shapes are the main UI contract. Apply: inline for one-off props, named `type`/`interface` for reuse. Fails: an anonymous 20-field type duplicated three times.
- `TS.01.04` **Arrays and tuples** [P1] · Why: tuples encode fixed positions. Apply: `string[]`, `Array<T>`, `[number, number]` for coordinates. Fails: `number[]` where the pair order matters.
- `TS.01.05` **Function types** [P1] · Why: callbacks are everywhere in UI. Apply: `(id: string) => void`, optional params, overloads only at boundaries. Fails: `Function` typed callbacks with no parameter safety.
- `TS.01.06` **Optional and readonly** [P1] · Why: documents mutation intent. Apply: `prop?:` for absent, `readonly` for immutable data. Fails: mutating a prop array and surprising the parent.
- `TS.01.07` **strict mode** [P0] · Why: catches null and implicit-any errors. Apply: `"strict": true`, plus `noUncheckedIndexedAccess`. Fails: a runtime crash from an unchecked array access.
- `TS.01.08` **noImplicitAny** [P0] · Why: silence hides design gaps. Apply: never leave a parameter untyped; fix the shape instead of annotating `any`. Fails: `any` propagating through five files.
- `TS.01.09` **Type assertions** [P1] · Why: escape hatch with risk. Apply: `as` only after a runtime check or at a validated boundary. Fails: `as User` on an unvalidated API response.
- `TS.01.10` **satisfies operator** [P1] · Why: validates without widening. Apply: `const config = {...} satisfies Config`. Fails: annotating and losing literal types for keys.
- `TS.01.11` **Type vs interface** [P2] · Why: mostly interchangeable, some differences. Apply: interface for extendable public shapes, type for unions and mapped types. Fails: declaration merging surprises from interfaces.

## §2 Unions, narrowing, discriminated unions — 11

- `TS.02.01` **Union types** [P0] · Why: models real states. Apply: `"idle" | "loading" | "error" | "success"`. Fails: a boolean `isLoading` plus `error` allowing impossible combinations.
- `TS.02.02` **Literal types** [P1] · Why: precise DOM and variant APIs. Apply: `"sm" | "md" | "lg"`, `as const` for arrays. Fails: a string prop accepting any typo.
- `TS.02.03` **Discriminated unions** [P0] · Why: exhaustive state handling. Apply: a shared `status` field, one interface per state, `switch` with `never` check. Fails: rendering `data` while `status === "loading"`.
- `TS.02.04` **Narrowing** [P0] · Why: the compiler follows control flow. Apply: `typeof`, `instanceof`, `in`, equality checks, custom guards. Fails: narrowing lost inside a callback after the check.
- `TS.02.05` **Type guards** [P1] · Why: reusable narrowing. Apply: `function isUser(x: unknown): x is User`, validate the shape. Fails: a guard returning true for almost anything.
- `TS.02.06` **Truthiness narrowing** [P1] · Why: handles nullish values. Apply: `if (value != null)`, avoid truthiness on `0` and `""`. Fails: an empty string treated as missing.
- `TS.02.07` **Exhaustiveness checks** [P0] · Why: new variants must not be forgotten. Apply: `default: const _x: never = state`. Fails: a new API status rendering blank.
- `TS.02.08` **Unknown vs any** [P0] · Why: `unknown` forces validation. Apply: type external input as `unknown`, narrow at the boundary. Fails: `any` from `JSON.parse` flowing into UI props.
- `TS.02.09` **Never** [P2] · Why: unreachable and exhaustive code. Apply: return type for throwing functions, exhaustiveness defaults. Fails: `never` used as a placeholder type.
- `TS.02.10` **Optional chaining typing** [P1] · Why: reflects runtime safety. Apply: `user?.address?.city` yields `string | undefined`. Fails: assuming a value exists after an optional chain.
- `TS.02.11` **Template literal types** [P2] · Why: typed string patterns. Apply: `` `on${Capitalize<Event>}` ``, CSS length patterns. Fails: over-constraining user-facing free text.

## §3 Generics & constraints — 11

- `TS.03.01` **Generic functions** [P0] · Why: type-preserving reuse. Apply: `<T>(items: T[]) => T | undefined`, let T infer from arguments. Fails: `any` in a helper that should preserve type.
- `TS.03.02` **Generic constraints** [P1] · Why: restricts what T can do. Apply: `<T extends { id: string }>`. Fails: accessing `.length` on an unconstrained T.
- `TS.03.03` **Default type parameters** [P2] · Why: ergonomic APIs. Apply: `<T = string>`. Fails: a default that hides a caller's mistake.
- `TS.03.04` **Generic components** [P0] · Why: tables, selects, and lists need it. Apply: `<T,>(props: ListProps<T>)`, infer from the items prop. Fails: a table typed as `any[]` losing all safety.
- `TS.03.05` **Keyof and indexed access** [P1] · Why: safe dynamic property access. Apply: `K extends keyof T`, `T[K]`. Fails: `obj[key as any]` mutating the wrong shape.
- `TS.03.06` **Generic inference pitfalls** [P1] · Why: inference widens or fails silently. Apply: annotate the variable, not just the call, when inference widens. Fails: `{}` inferred from an empty array literal.
- `TS.03.07` **Variance** [P2] · Why: explains assignability surprises. Apply: arrays are covariant, function params contravariant; prefer readonly inputs. Fails: pushing a Dog into a `Animal[]` typed as `Cat[]`.
- `TS.03.08` **Generic hooks** [P1] · Why: reusable data hooks. Apply: `useQuery<T>`, expose `data: T | undefined`. Fails: a hook returning `any` and defeating the point.
- `TS.03.09` **Const type parameters** [P2] · Why: preserves literal types. Apply: `<const T extends readonly string[]>`. Fails: a widened tuple where exact keys were needed.
- `TS.03.10` **Overloads vs unions** [P1] · Why: overloads complicate inference. Apply: prefer a union of option objects; reserve overloads for public APIs. Fails: 6 overloads that fail to infer the common case.
- `TS.03.11` **Generic naming** [P2] · Why: readability. Apply: `T`, `K`, `V` for generic roles, descriptive names for domain types (`TUser`, `TResult`). Fails: five single letters with no meaning.

## §4 Utility, mapped, conditional types — 10

- `TS.04.01` **Partial and Required** [P1] · Why: patch and complete shapes. Apply: `Partial<User>` for updates, `Required<T>` for validated config. Fails: a partial user rendered as complete.
- `TS.04.02` **Pick and Omit** [P0] · Why: derive narrow contracts. Apply: `Pick<User, "id" | "name">`, `Omit<Props, "className">`. Fails: copy-pasting a subset type that drifts from the source.
- `TS.04.03` **Record** [P0] · Why: typed dictionaries. Apply: `Record<Status, string>`, `Record<string, Item>` with care. Fails: `Record<Status, string>` missing a new status (caught) vs index signature (silent).
- `TS.04.04` **ReturnType and Parameters** [P1] · Why: derive from implementation. Apply: `ReturnType<typeof fn>` for SDK functions. Fails: manually duplicating a return type that changes.
- `TS.04.05` **Mapped types** [P1] · Why: transform shapes systematically. Apply: `{ [K in keyof T]: T[K] | null }`, `as` key remapping. Fails: losing optional modifiers accidentally.
- `TS.04.06` **Conditional types** [P2] · Why: type-level branching. Apply: `T extends string ? A : B`, distribute over unions. Fails: a conditional distributing when you wanted a single check.
- `TS.04.07` **infer** [P2] · Why: extract types in conditionals. Apply: `T extends Promise<infer U> ? U : T`. Fails: an `infer` in a non-conditional position.
- `TS.04.08` **Template literal manipulation** [P2] · Why: typed event and CSS names. Apply: `Uppercase`, `Capitalize`, `Replace`. Fails: a combinatorial explosion of union members.
- `TS.04.09` **Exclude and Extract** [P1] · Why: filter union members. Apply: `Exclude<Status, "idle">`. Fails: excluding a member that no longer exists with no error.
- `TS.04.10` **Utility type readability** [P1] · Why: stacked utilities are unreadable. Apply: name the intermediate type. Fails: `Omit<Pick<Partial<User>, "id">, never>` in a signature.

## §5 Modules, declaration files, config — 9

- `TS.05.01` **Module syntax** [P0] · Why: matches ESM. Apply: `import type` for types, value imports for runtime, `export type`. Fails: types pulled into the bundle.
- `TS.05.02` **verbatimModuleSyntax** [P2] · Why: guarantees type-only elision. Apply: `import type`, enable the flag for ESM output. Fails: runtime imports of files that vanish in the build.
- `TS.05.03` **Declaration files** [P1] · Why: untyped libraries. Apply: `declare module "pkg"`, minimal accurate shapes, or install `@types/*`. Fails: `any` declarations that mask real bugs.
- `TS.05.04` **tsconfig essentials** [P0] · Why: config drives correctness and build. Apply: `target`, `module`, `moduleResolution`, `strict`, `paths`, `noEmit` for bundlers. Fails: `moduleResolution: node` failing to resolve `exports` maps.
- `TS.05.05` **Project references** [P1] · Why: faster monorepo builds. Apply: `composite`, `references`, shared `tsconfig.base.json`. Fails: every package re-checking the whole repo.
- `TS.05.06` **Path aliases** [P1] · Why: readable imports. Apply: `paths` plus bundler alias must match. Fails: aliases working in the editor but failing at build.
- `TS.05.07` **Declaration emit** [P2] · Why: publishing types. Apply: `declaration: true`, `declarationMap`, verify the published shape. Fails: internal types leaking into the public API.
- `TS.05.08` **Dom lib types** [P1] · Why: browser APIs need the lib. Apply: `lib: ["DOM", "ES2022"]` for web, exclude for workers. Fails: `document` typed in a worker.
- `TS.05.09` **Skip lib check trade-off** [P2] · Why: speed vs catching errors in dependencies. Apply: `skipLibCheck: true` is pragmatic; still pin and audit deps. Fails: a broken dependency type silently accepted.

## §6 Type-safe UI & data patterns — 8

- `TS.06.01` **Discriminated props** [P0] · Why: prevents impossible component APIs. Apply: union of prop shapes with a `variant` discriminant. Fails: `icon` and `iconOnly` both set.
- `TS.06.02` **Polymorphic components** [P1] · Why: `as` props that keep semantics. Apply: generic `as` with `ComponentPropsWithoutRef`, keep it simple. Fails: a 40-line type that breaks inference.
- `TS.06.03` **Event handler typing** [P0] · Why: correct event targets. Apply: `React.ChangeEvent<HTMLInputElement>`, or `Event & { currentTarget: HTMLInputElement }` in vanilla. Fails: `any` events losing `value`.
- `TS.06.04` **Validated boundaries** [P0] · Why: the API lies. Apply: parse JSON as `unknown`, validate with a schema, map to a domain type. Fails: `as User` on a 500 error HTML body.
- `TS.06.05` **Branded types** [P2] · Why: distinguishes IDs that are both strings. Apply: `type UserId = string & { __brand: "UserId" }`. Fails: passing a product ID where a user ID is expected.
- `TS.06.06` **Exhaustive UI rendering** [P0] · Why: every state gets a view. Apply: switch on the discriminated status with a `never` default. Fails: a new state rendering `undefined`.
- `TS.06.07` **Type-safe design tokens** [P1] · Why: prevents token typos. Apply: `keyof typeof tokens`, generate types from the token source. Fails: `color="brand-blue"` not existing at runtime.
- `TS.06.08` **Zod-style schemas** [P1] · Why: one source for runtime and compile-time types. Apply: schema-first, `z.infer`, validate at the boundary. Fails: hand-written types diverging from the validator.
