[CharacterEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/characters/CharacterEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectEqualsFailNoMessage() {
		char valueA = '\u2151';
		char valueB = valueA;
		try
		{
			if(checker.isCharacterEquals(this, valueA, valueB))
			{
				failer.failCharacterEquals(this, "valueA", "valueB");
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
	public void testObjectEqualsFailMessage() {
		char valueA = '\u2151';
		char valueB = valueA;
		try
		{
			if(checker.isCharacterEquals(this, valueA, valueB))
			{
				failer.failCharacterEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testObjectEqualsNoFail() {
		char valueA = '\u2152';
		char valueB = '\u2151';
		if(checker.isCharacterEquals(this, valueA, valueB))
		{
			failer.failCharacterEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*CharacterEqualsTest.testObjectEqualsFailNoMessage: Character 'valueA'(⅑) is equal to Character 'valueB'(⅑).*

*CharacterEqualsTest.testObjectEqualsFailMessage: Character 'valueA'(⅑) is equal to Character 'valueB'(⅑). Extra info goes here.*