**Obtener el elemento seleccionado de un 'select'**

`$('select').on('change', function (e) {`
    `var optionSelected = $("option:selected", this);`
    `var valueSelected = this.value;`
    `....`
`});`