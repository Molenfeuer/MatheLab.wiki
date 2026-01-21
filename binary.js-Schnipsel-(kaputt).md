`toHex()` geht vermutlich nicht, weil wenn die Länge vom Schema z.B. 7 ist, dann ist 7%4 nicht 0 sondern 3, also greift dass `if ( remainder == 0 )` beim ersten Wert nicht und Value.val bzw. Value ist null!

```js
class Binary extends MathBase {
  constructor( scheme = '' ) {
    super( scheme );
    
    if ( scheme.replaceAll( '0', '' ).replaceAll( '1', '' ) )
      throw new TypeError( 'A Binary can only contain 1 and 0.' );
  }

  // Umrechnung Dezimal → Hexadezimalzahl (skript-06: Beispiel 6.5.1)
  toInteger() {
    let result = 0;
    const n = this.scheme.length - 1;

    for ( let i = 0; i <= n; i++ ) {
      if ( this.scheme[i] == '0' )
        continue;

      result += Math.pow( 2, n - i );
    }

    return new Integer( result.toString() );
  }

  #toHexSymbol( value = 0 ) {
    if ( value < 0 || value > 16 )
      return null;

    switch( value ) {
      case 10: return 'A';
      case 11: return 'B';
      case 12: return 'C';
      case 13: return 'D';
      case 14: return 'E';
      case 15: return 'F';
      default: return value.toString();
    }
  }

  toHex() {
    let values = [];
    let value;
    for ( let i = ( this.scheme.length - 1); i >= 0; i-- ) {
      let remainder = i%4;

      if ( remainder == 0 ) {
        value = { val: 0 };
        values.unshift( value );
      }

      if ( this.scheme[i] == '0' )
        continue;

      value.val += Math.pow( 2, remainder );
    }

    let result = '';
    values.forEach( v => {
      result += this.#toHexSymbol( v.val );
    })

    return result;
  }

  [Symbol.toPrimitive]( hint ) {
    return this.toInteger().valueOf();
  }
}
```