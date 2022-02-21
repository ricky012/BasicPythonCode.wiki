# Swap the variable without using the third variable:
      def swap_variable(first,second):
          first=first+second
          second=first-second
          first=first-second
          return first,second

# What is the use of the seed in random method:
  Seed is use initiate the random variable generator when implementing random generator.
  example:
  #
   import random
   import datetime
   random.seed(datetime.time())
   random.randint(12,89)
   The important thing is remember is if we seed same value twice the random number generator will generate the same value.

# Calculate the GCD between the two values.
  def gcd(a,b):
     if a>1 and b>1:
        if a%b==0:
           return b
        else:
           return gcd(b,a%b)
 


 


 


