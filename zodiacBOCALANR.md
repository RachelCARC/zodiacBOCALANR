def zodiacSign(zodiac_check): # This function takes the returned (zodiac_check) and returns the corresponding Zodiac sign.
    if zodiac_check == 0:
        return "Rat (鼠 / Shǔ)"
    elif zodiac_check == 1:
        return "Ox (牛 / Niú)"
    elif zodiac_check == 2:
        return "Tiger (虎 / Hǔ)"
    elif zodiac_check == 3:
        return "Rabbit (兔 / Tù)"
    elif zodiac_check == 4:
        return "Dragon (龙 / Lóng)"
    elif zodiac_check == 5:
        return "Snake (蛇 / Shé)"
    elif zodiac_check == 6:
        return "Horse (马 / Mǎ)"
    elif zodiac_check == 7:
        return "Goat (羊 / Yáng)"
    elif zodiac_check == 8:
        return "Monkey (猴 / Hóu)"
    elif zodiac_check == 9:
        return "Rooster (鸡 / Jī)"
    elif zodiac_check == 10:
        return "Dog (狗 / Gǒu)"
    elif zodiac_check == 11:
        return "Pig (猪 / Zhū)"

birth_year = int(input("Enter your birth year: ")) # This line asks the user to input their birth year

if birth_year < 1900:
    print("Invalid year, it should not be earlier than 1900.") # This line checks if the inputed year is less than 1900
else:
    zodiac_check = (birth_year - 1900) % 12 # This line calculates the zodiac sign from on the birth year
    print(zodiacSign(zodiac_check))