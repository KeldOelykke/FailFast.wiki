[CharacterNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/characters/CharacterNotEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotEqualsFailNoMessage() {
		char valueA = '\u2151';
		char valueB = '\u2152';
		try
		{
			if(checker.isCharacterNotEquals(this, valueA, valueB))
			{
				failer.failCharacterNotEquals(this, "valueA", "valueB");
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
	public void testObjectNotEqualsFailMessage() {
		char valueA = '\u2152';
		char valueB = '\u2151';
		try
		{
			if(checker.isCharacterNotEquals(this, valueA, valueB))
			{
				failer.failCharacterNotEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testObjectNotEqualsNoFail() {
		char valueA = '\u2152';
		char valueB = valueA;
		if(checker.isCharacterNotEquals(this, valueA, valueB))
		{
			failer.failCharacterNotEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*CharacterNotEqualsTest.testObjectNotEqualsFailNoMessage: Character 'valueA'(⅑) is NOT equal to Character 'valueB'(⅒).*

*CharacterNotEqualsTest.testObjectNotEqualsFailMessage: Character 'valueA'(⅒) is NOT equal to Character 'valueB'(⅑). Extra info goes here.*