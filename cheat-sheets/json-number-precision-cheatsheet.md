# JSON Number Precision Cheat Sheet #

JavaScript parses JSON numbers as `Number` values. Valid JSON syntax does not guarantee that every numeric token can be represented exactly.

## A round-trip can change an identifier ##

```javascript
const raw = '{"id":9007199254740993}';
const parsed = JSON.parse(raw);
console.log(parsed.id); // 9007199254740992
console.log(Number.isSafeInteger(parsed.id)); // false
console.log(JSON.stringify(parsed)); // {"id":9007199254740992}
```

`Number.MAX_SAFE_INTEGER` is `9007199254740991`. Above that bound, not all integer values are distinguishable. A reviver receives an already-parsed numeric value, so converting that value to a string cannot recover lost digits.

## Choose the representation at the boundary ##

- If the API contract allows it, encode identifiers as strings: `{"id":"9007199254740993","postalCode":"00123"}`.
- Do not quote all numbers indiscriminately. Counts and measurements may have numeric schema requirements.
- For exact arithmetic, agree on decimal strings, scaled integers, or an arbitrary-precision parser with the receiving system.
- Formatting whitespace can preserve original numeric tokens; parsing and serializing objects has different guarantees.
- Check exported files and downstream applications too. A spreadsheet can infer numeric types and round a preserved identifier.

## Practice ##

Compare the raw example, the parsed object, and the serialized result. Then change the identifier to a JSON string and repeat. Explain why the second round-trip preserves the digits. This is an original practice exercise, not a reported interview question.

## References ##

- [MDN: Number.MAX_SAFE_INTEGER](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER).
- [BestJSON: Preserve Large Numbers and Identifiers in JSON](https://bestjson.com/learn/json-large-numbers) explains token formatting and structural conversion. This is an affiliated resource, not an independent endorsement.
