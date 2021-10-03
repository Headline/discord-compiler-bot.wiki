# Welcome
**Hello new Compiler bot users!**

Compiler bot supports lots of different things, so bear with this quick guide for a moment to quickly get you up to speed.

First things first check out the bot's `;help` command. For more specific help on a command you can execute `;help <cmd>`.

## 1. Limitations

## 2. Hello World
Here's an example with a compilation request for a hello world program in the python language.

##### _Figure 2.1_
``````
;compile
```python
print("Hello world!")
```
``````


#### A quick word about code blocks

If you don't already know: `````` ``` `````` indicates the start and end of a code block, by putting the language immediately after the first set of them, discord will syntax-highlight your code. 

Most of the time the compiler bot is able to identify what programming language you're using from this, but if you want to be specific you may specify it, too. That looks like the following.

##### _Figure 2.2_
``````
;compile python
```
print("Hello world!")
```
``````

If you ever mess up and your code doesn't compile, edit your original message and the bot will re-run it. Or if you give up just delete your message and the bot will delete theirs.

## 3. Other Languages  & Compilers

Compiler supports many different languages with many different compilers. Lets take a look at how to view them.

### 3.1 Languages
If you want to see all of the languages compiler supports, type `;languages`.

### 3.2 Compilers
If you want to see all compilers/interpreters you can use for any *language*, you can type `;compilers <language>`. For example, `;compilers c++`.

*Note: Keep in mind the **bold** text for each compiler type. If you want to use a specific compiler, then this **bolded text** must be specified instead of the language like in [*figure 2.2*](#figure-12).

### 3.3 Assembly
Any language shown in the `;languages` list that *has an asterisks(\*)* can have it's assembly inspected. Instead of `;compile` you will use `;asm`, but its usage is the same.

### 3.4 Formatting
If someone ever posts code that is ill-formatted you may quote the message containing the codeblock and type `;format`. See `;formats` for all options, but the default (clang-format's WebKit) should work fine for most situations.

## 4. Advanced Usage
If you're interested in what more you can do with Compiler, check out the [advanced usage guide](https://github.com/Headline/discord-compiler-bot/wiki/Advanced-Usage)!

## 4. Support Server

Once again if you have any questions visit our [support server](https://discord.com/invite/nNNEZ6s) and we can help you out! Or come just to say hi and bring us some 🍪s.