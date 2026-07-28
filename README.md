
def split_even_odd(numbers):
    even = []
    odd = []

    for number in numbers:
        if number % 2 == 0:
            even.append(number)
        else:
            odd.append(number)

    return even, odd


if __name__ == "__main__":
    values = [1, 2, 3, 4, 5, 6, 7, 8]

    even_numbers, odd_numbers = split_even_odd(values)

    print(f"Numbers: {values}")
    print(f"Even numbers: {even_numbers}")
    print(f"Odd numbers: {odd_numbers}")
