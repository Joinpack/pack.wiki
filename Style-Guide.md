The following is an evolving list of styles that are used in the codebase.

## General

- Ensure that your code looks consistent with the code surrounding it.
- Strings should use single quotes (') throughout Typescript.
- Prefer having comments on their own line (above the code that's being commented on), as opposed to next to a line. The exception is when you need to disable a linter warning for a specific line.
- The last character in each file should be a newline. (If you're using Sublime, you can enforce this locally by adding "ensure_newline_at_eof_on_save": true to your user preferences file.)

## Typescript

- Use extra parentheses to break up lines.
- Indentation is always 2 spaces.
- Try to start only function names with verbs to help distinguish them from variables
  For example:
    - For a boolean variable to check if a card is displayed:
      - Correct: `cardIsDisplayed`
      - Wrong: `isCardDisplayed`
    - For a function to check if a card is displayed:
      - Correct: `isCardDisplayed()`
      - Wrong: `cardIsDisplayed()`
- Declare a variable before usage. For instance:

  **Wrong Usage:**
  ```typescript
  exampleVar = true;
  if (someCondition) {
    exampleVar = false;
  }
  ```
  **Right Usage:**
  ```typescript
  var exampleVar = true;
  if (someCondition) {
    exampleVar = false;
  }
  ```
- All loop variables should be declared. For instance:
  **Wrong usage:**
  ```typescript              
  for (item in itemList) {
    ...
  }
  ```
  **Right usage:**
  ```typescript              
  for (var item in itemList) {
    ...
  }
  ```   
- Do not add new properties to a declared variable. Ensure that all properties are declared in the variable declaration. For instance:

  **Wrong usage:**
  ```typescript              
  var person = {
    name: 'name',
    age: 'age'
  };
  if (someCondition) {
    person.address = 'address';
  }
  ```
  **Right usage:**
  ```typescript              
  var person = {
    name: 'name',
    age: 'age',
    address: null
  };
  if (someCondition) {
    person.address = 'address';
  }
  ``` 
- Always initialize a variable at declaration. If you do not want a specific value at declaration, initialize the variable with a null value. For instance:

  **Wrong usage:**
  ```typescript              
  var person;
  if (someCondition) {
    person = 'name';
  }
  ```
  **Right usage:**
  ```typescript              
  var person = null;
  if (someCondition) {
    person = 'name';
  }
  ``` 
- Do not overwrite the variable with a different type. Instead create a new variable whenever you have a different use case. For instance:

  **Wrong usage:**
  ```typescript              
  var person = {
    name: 'name',
    schoolName: 'school name'
  };
  ...
  person = {
    name: 'name',
    officeName: 'office name'
  };
  ```
  **Right usage:**
  ```typescript              
  var personForSchool = {
    name: 'name',
    schoolName: 'school name'
  };
  ...
  var personForOffice = {
    name: 'name',
    officeName: 'office name'
  };
  ``` 
- If you get compilation error which says that a property does not exist on a particular type, go through the type definitions of the type and do a type casting if required. For instance:
  ```typescript              
  var checkMismatch = function(searchQuery) {
    var isMismatch = true;
    $('.oppia-search-bar-input').each(function(index) {
      if ((<string>$(this).val()).trim() === searchQuery) {
        isMismatch = false;
      }
    });
    return isMismatch;
  };
  ```
  Here `$(this).val()` is type casted to a string by using `<string>$(this).val()`
  If we do not use a typecast, typescript will give a error `Property 'trim' does not exist on type 'string | number | string[]'` since val can be a string or a number or a string array. So, to use trim we specifically need it as a string. 

  In many cases, you may also need to typecast to `<any>` first and then to the desired type. For example, for converting a number to string, you will need `<string><any>` because neither type sufficiently overlaps with the other.

  You can add a new custom type definitions if type casting is not possible. In the file `typings/custom-element-defs.d.ts`, we add a new property to `HTMLElement` by adding a custom type defintion. In this type casting cannot be used, since we are adding a new property to the existing type instead of changing it to some other type.

## Credits
Some of these were based on (and shamelessly copied from) the [Oppia style guide](https://github.com/oppia/oppia/wiki/Coding-style-guide)