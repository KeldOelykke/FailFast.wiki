[EnumEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/enums/EnumEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testEnumNullEqualsEnumNullFail() {
		EFoo referenceA = null;
		EFoo referenceB = null;
		try
		{
			if(checker.isEnumEquals(this, referenceA, referenceB))
			{
				failer.failEnumEquals(this, "referenceA", "referenceB");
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
	public void testEnumNullEqualsEnumNotNullNoFail() {
		EFoo referenceA = null;
		EFoo referenceB = EFoo.VALUE_A;
		{
			if(checker.isEnumEquals(this, referenceA, referenceB))
			{
				failer.failEnumEquals(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testEnumNotNullEqualsEnumNullNoFail() {
		EFoo referenceA = EFoo.VALUE_B;
		EFoo referenceB = null;
		{
			if(checker.isEnumEquals(this, referenceA, referenceB))
			{
				failer.failEnumEquals(this, "referenceA", "referenceB");
			}
		}
		assertTrue("Expected referenceA & referenceB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testEnumEqualsFailNoMessage() {
		EFoo referenceA = EFoo.VALUE_A;
		EFoo referenceB = referenceA;
		try
		{
			if(checker.isEnumEquals(this, referenceA, referenceB))
			{
				failer.failEnumEquals(this, "referenceA", "referenceB");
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
	public void testEnumEqualsFailMessage() {
		EFoo referenceA = EFoo.VALUE_B;
		EFoo referenceB = EFoo.VALUE_B;
		try
		{
			if(checker.isEnumEquals(this, referenceA, referenceB))
			{
				failer.failEnumEquals(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testEnumEqualsNoFail() {
		EFoo referenceA = EFoo.VALUE_A;
		EFoo referenceB = EFoo.VALUE_B;
		if(checker.isEnumEquals(this, referenceA, referenceB))
		{
			failer.failEnumEquals(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testEnumFooEqualsEnumBarNoFail() {
		EFoo referenceA = EFoo.VALUE_A;
		EBar referenceB = EBar.VALUE_A;
		if(checker.isEnumEquals(this, referenceA, referenceB))
		{
			failer.failEnumEquals(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*EnumEqualsTest.testEnumNullEqualsEnumNullFail: Enum 'referenceA'(null) is equal to Enum 'referenceB'(null).*

*EnumEqualsTest.testEnumEqualsFailMessage: Enum 'referenceA'(EFoo.VALUE_B) is equal to Enum 'referenceB'(EFoo.VALUE_B). Extra info goes here.*

*EnumEqualsTest.testEnumEqualsFailNoMessage: Enum 'referenceA'(EFoo.VALUE_A) is equal to Enum 'referenceB'(EFoo.VALUE_A).*
