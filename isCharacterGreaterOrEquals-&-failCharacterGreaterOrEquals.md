[CharacterGreaterOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/characters/CharacterGreaterOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		char valueA = '\u2153';
		char valueB = '\u2152';
		try
		{
			if(checker.isCharacterGreaterOrEquals(this, valueA, valueB))
			{
				failer.failCharacterGreaterOrEquals(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailMessage() {
		char valueA = '\u2152';
		char valueB = '\u2151';
		try
		{
			if(checker.isCharacterGreaterOrEquals(this, valueA, valueB))
			{
				failer.failCharacterGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

	@Test(expected=FailFastException.class)
	public void testComparableEqualsFailNoMessage() {
		char valueA = '\u2152';
		char valueB = '\u2152';
		try
		{
			if(checker.isCharacterGreaterOrEquals(this, valueA, valueB))
			{
				failer.failCharacterGreaterOrEquals(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testComparableEqualsFailMessage() {
		char valueA = '\u2153';
		char valueB = '\u2153';
		try
		{
			if(checker.isCharacterGreaterOrEquals(this, valueA, valueB))
			{
				failer.failCharacterGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testComparableGreaterOrEqualsNoFail() {
		char valueA = '\u2150';
		char valueB = '\u2151';
		if(checker.isCharacterGreaterOrEquals(this, valueA, valueB))
		{
			failer.failCharacterGreaterOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*CharacterGreaterOrEqualsTest.testComparableEqualsFailNoMessage: Character 'valueA'(⅒) is greater than or equal to Character 'valueB'(⅒).*

*CharacterGreaterOrEqualsTest.testComparableGreaterFailMessage: Character 'valueA'(⅒) is greater than or equal to Character 'valueB'(⅑). Extra info goes here.*

*CharacterGreaterOrEqualsTest.testComparableEqualsFailMessage: Character 'valueA'(⅓) is greater than or equal to Character 'valueB'(⅓). Extra info goes here.*

*CharacterGreaterOrEqualsTest.testComparableGreaterFailNoMessage: Character 'valueA'(⅓) is greater than or equal to Character 'valueB'(⅒).*