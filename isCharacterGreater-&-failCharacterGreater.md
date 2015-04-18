[CharacterGreaterTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/characters/CharacterGreaterTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		char valueA = '\u2153';
		char valueB = '\u2152';
		try
		{
			if(checker.isCharacterGreater(this, valueA, valueB))
			{
				failer.failCharacterGreater(this, "valueA", "valueB");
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
		char valueA = '\u2153';
		char valueB = '\u2152';
		try
		{
			if(checker.isCharacterGreater(this, valueA, valueB))
			{
				failer.failCharacterGreater(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableGreaterNoFail() {
		char valueA = '\u2150';
		char valueB = '\u2151';
		if(checker.isCharacterGreater(this, valueA, valueB))
		{
			failer.failCharacterGreater(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*CharacterGreaterTest.testComparableGreaterFailMessage: Character 'valueA'(⅓) is greater than Character 'valueB'(⅒). Extra info goes here.*

*CharacterGreaterTest.testComparableGreaterFailNoMessage: Character 'valueA'(⅓) is greater than Character 'valueB'(⅒).*