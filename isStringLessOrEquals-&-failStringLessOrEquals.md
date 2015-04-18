[StringLessOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringLessOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		String referenceA = "_a.abc";
		String referenceB = "a.abc";
		try
		{
			if(checker.isStringLessOrEquals(this, referenceA, referenceB))
			{
				failer.failStringLessOrEquals(this, "referenceA", "referenceB");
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
		String referenceA = "a.abc";
		String referenceB = "a.abd";
		try
		{
			if(checker.isStringLessOrEquals(this, referenceA, referenceB))
			{
				failer.failStringLessOrEquals(this, "referenceA", "referenceB", "Extra info goes here");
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
		String referenceA = "a.abd";
		String referenceB = "a.abd";
		try
		{
			if(checker.isStringLessOrEquals(this, referenceA, referenceB))
			{
				failer.failStringLessOrEquals(this, "referenceA", "referenceB");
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
		String referenceA = "_a.abd";
		String referenceB = "_a.abd";
		try
		{
			if(checker.isStringLessOrEquals(this, referenceA, referenceB))
			{
				failer.failStringLessOrEquals(this, "referenceA", "referenceB", "Extra info goes here");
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
		String referenceA = "a.abd";
		String referenceB = "a.abc";
		if(checker.isStringLessOrEquals(this, referenceA, referenceB))
		{
			failer.failStringLessOrEquals(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringLessOrEqualsTest.testComparableEqualsFailNoMessage: String 'referenceA'(a.abd) is less than or equal to String 'referenceB'(a.abd).*

*StringLessOrEqualsTest.testComparableLessFailMessage: String 'referenceA'(a.abc) is less than or equal to String 'referenceB'(a.abd). Extra info goes here.*

*StringLessOrEqualsTest.testComparableEqualsFailMessage: String 'referenceA'(_a.abd) is less than or equal to String 'referenceB'(_a.abd). Extra info goes here.*

*StringLessOrEqualsTest.testComparableLessFailNoMessage: String 'referenceA'(_a.abc) is less than or equal to String 'referenceB'(a.abc).*
