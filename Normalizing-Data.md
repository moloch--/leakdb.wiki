## Overview



## Adding Parsers

Additional or custom format parsers can quickly be added to the normalizer script. To create a new subclass of the `Parser` class. Sub-classes should have `name` (string), a `pattern` (regex), and implement a `parse_line` function. 

For example, say we want to parse the following format:

```
johndoe@gmail.com:hunter2
janedoe@gmail.com:monkey3
```

As we can see the format is the email address and password separated with a colon `:` and delimited with a newline `\n`:

#### Colon/Newline Parser

```python3
class ColonNewlineParser(Parser):
    ''' Parses colon/newline delimited text files '''

    name = 'colon-newline'
    pattern = re.compile(Parser.email_regex+r':'+Parser.password_regex)

    def parse_line(self, line):
        ''' Parse a colon newline delimited line '''
        if not self.pattern.match(line):
            return None
        parts = line.split(':')
        email = parts[0]
        password = ''.join(parts[1:])
        if '@' in email:
            user, domain = email.split('@')
            return email, user, domain, password
```

* `name` - The name of the parser
* `pattern` - Should be a regex matched against each line of a file, if the line does not match the `pattern` you should return `None`. The parent class `Parser` implements a few common regexes that can be reused e.g., `Parser.email_regex`.
* `parse_line` - This function is called for each line in a file. It should parse the line and return `email`, `user`, `domain` and `password`, or `None` if the line is invalid. If the file is not newline delimited you can also overload the `parse_file` function (which calls `parse_line`).
 
