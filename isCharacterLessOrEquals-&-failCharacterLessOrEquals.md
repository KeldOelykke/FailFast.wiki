[CharacterLessOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/characters/CharacterLessOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		char valueA = '\u2151';
		char valueB = '\u2151';
		try
		{
			if(checker.isCharacterLessOrEquals(this, valueA, valueB))
			{
				failer.failCharacterLessOrEquals(this, "valueA", "valueB");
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
			if(checker.isCharacterLessOrEquals(this, valueA, valueB))
			{
				failer.failCharacterLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
			if(checker.isCharacterLessOrEquals(this, valueA, valueB))
			{
				failer.failCharacterLessOrEquals(this, "valueA", "valueB");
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
		char valueA = '\u2152';
		char valueB = '\u2152';
		try
		{
			if(checker.isCharacterLessOrEquals(this, valueA, valueB))
			{
				failer.failCharacterLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableLessOrEqualsNoFail() {
		char valueA = '\u2152';
		char valueB = '\u2151';
		if(checker.isCharacterLessOrEquals(this, valueA, valueB))
		{
			failer.failCharacterLessOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*CharacterLessOrEqualsTest.testComparableEqualsFailNoMessage: Character 'valueA'(⅒) is less than or equal to Character 'valueB'(⅒).*

*CharacterLessOrEqualsTest.testComparableLessFailMessage: Character 'valueA'(⅑) is less than or equal to Character 'valueB'(⅒). Extra info goes here.*

*CharacterLessOrEqualsTest.testComparableEqualsFailMessage: Character 'valueA'(⅒) is less than or equal to Character 'valueB'(⅒). Extra info goes here.*

*CharacterLessOrEqualsTest.testComparableLessFailNoMessage: Character 'valueA'(⅑) is less than or equal to Character 'valueB'(⅑).*