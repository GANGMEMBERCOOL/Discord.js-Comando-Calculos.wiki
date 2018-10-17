Utilize esses códigos apenas para comandos de (BOT) em JS, esse comando serve para cálculos!
Ou seja caso alguém quer fazer cálculos em seu servidor esta ai o comando 👍 

var math = require('mathjs');

exports.run = (bot, message, args, command) => {
    console.log(`[${message.author.tag}] [${message.author.id}] fez o comando [${command}.js]`)
    let input = args.join(" ");
    if (!input) {
        message.reply('__Você deve fornecer uma equação a ser resolvida na calculadora!__');
        return;
    }

    const question = args.join(" ");

    let answer;
    try {
        answer = math.eval(question);
    } catch (err) {
        return message.reply(`**Questão invalida** ${err}`);
    }

    const Discord = require('discord.js');
    const embed = new Discord.RichEmbed()
        .setThumbnail("https://images-na.ssl-images-amazon.com/images/I/31QYTepQomL.png")
        .setColor('RANDOM')
        .addField("**Questão:**", question, true)
        .addField("**Responda:**", answer)

    message.channel.send({
        embed
    })
};