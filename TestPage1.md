




`
# Example of caesar cipher implementation

def translate_string(mode, message, key):
    if mode[0] == 'd':
        key = -key
    translated = ''
    for symbol in message:
        if symbol.isalpha():
            num = ord(symbol)
            num += key
            if symbol.isupper():
                if num > ord('Z'):
                    num -= 26
                elif num < ord('A'):
                    num += 26
            elif symbol.islower():
                if num > ord('z'):
                    num -= 26
                elif num < ord('a'):
                    num += 26
                translated += chr(num)
        else:
            translated += symbol
    return translated


def main():
    encrypted = translate_string('e', 'test is test 1', 7)
    print(f'encrypted is: {encrypted}')
    decrypted = translate_string('d', encrypted, 7)
    print(f'decrypted is: {decrypted}')


if __name__ == '__main__':
    main()
`