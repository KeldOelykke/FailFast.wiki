[CharacterLessTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/characters/CharacterLessTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		char valueA = '\u2151';
		char valueB = '\u2152';
		try
		{
			if(checker.isCharacterLess(this, valueA, valueB))
			{
				failer.failCharacterLess(this, "valueA", "valueB");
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
	public void testComparableLessFailMessage() {
		char valueA = '\u2151';
		char valueB = '\u2152';
		try
		{
			if(checker.isCharacterLess(this, valueA, valueB))
			{
				failer.failCharacterLess(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableLessNoFail() {
		char valueA = '\u2152';
		char valueB = '\u2151';
		if(checker.isCharacterLess(this, valueA, valueB))
		{
			failer.failCharacterLess(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*CharacterLessTest.testComparableLessFailMessage: Character 'valueA'(⅑) is less than Character 'valueB'(⅒). Extra info goes here.*

*CharacterLessTest.testComparableLessFailNoMessage: Character 'valueA'(⅑) is less than Character 'valueB'(⅒).*